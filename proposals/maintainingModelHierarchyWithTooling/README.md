# Maintaining Model Hierarchy with Tooling

## Summary

We share the goal of the
[Self-Assembling Model Hierarchy](https://github.com/PixarAnimationStudios/OpenUSD-proposals/tree/main/proposals/selfAssemblingModelHierarchy)
proposal: a missing `group` tag on an intermediate scope silently hides the
models beneath it, and this matters more now that path expressions let model
hierarchy affect rendering.

We propose a different remedy.  Inferring model hierarchy during stage
population cannot distinguish broken hierarchies from valid ones that end at
non-model prims, so it would change the behavior of existing assets (see
[Why Not Change the Population Rule](#why-not-change-the-population-rule)).
Instead, we propose keeping model-hierarchy semantics as they are and making
correct hierarchies easy to build and maintain.  The key is to fix the hierarchy
at the moment an operation would break it, which is how Houdini Solaris already
does it today.  Concretely:

1. A core helper that reports, and optionally repairs, the ancestors that keep
   a prim out of model hierarchy.
2. A model-hierarchy validator, with fixes built on that helper.
3. Checks at operation time, including reporting namespace edits that would
   break model hierarchy.
4. Optionally, an Xformable `ModelGroup` prim type with a fallback
   `kind = "group"`.

## Prior Art: Houdini Solaris

Solaris edits USD directly, and it keeps model hierarchy valid with tooling
alone:

- Any operation that creates a prim can also assign it a kind.  When it does,
  Solaris authors the kinds that newly created ancestors need for a valid
  hierarchy.  It does not overwrite kinds on ancestors that already exist.
- Adding a reference with the "Automatic" kind option inspects the composed kind
  of each prim that received the reference and, if it is a model, authors kinds
  on its ancestors as needed.
- A future version of Houdini will include a model-hierarchy validator, with
  fixes, built on the USD Validation framework.

This shows that a USD editor can keep model hierarchy correct as the user works,
without continuously validating the whole stage and without deferring the
problem until the user saves their work.  The fix happens in the operations that
build hierarchy: creating prims and adding references.  Reparenting fits the
same pattern, which [section 3](#3-checks-at-operation-time) addresses.  We'd
like to make that approach easy for every editor and pipeline.

## Proposal

### 1. A model-hierarchy repair helper

Given a path, the helper reports which ancestors keep it out of model hierarchy,
and can optionally author `kind = "group"` on them, or a caller-specified kind
derived from `group`, such as a site-specific group kind.  Callers that need
different kinds on different ancestors can author them from the report.  It
takes a path rather than a prim so that tools can use it while creating a prim,
before the prim or some of its ancestors exist.  When an ancestor blocks the
hierarchy and has no unambiguous fix, for example a `component` ancestor, the
helper reports it but does not modify it.  The choice there (demote the
descendant, change the ancestor, or leave it) belongs to the user or tool.

This is the same operation as Solaris's `fixKindHierarchy`.  We leave the exact
API open.

### 2. Validator and fixer

We propose a USD Validation validator for invalid model hierarchy: models under
non-group ancestors, models nested under components, and the other cases the
rules exclude.  Its fixes are built on the helper.  The validator reasons only
about kinds and the model-hierarchy rules, not about prim types.  This serves
batch and pipeline checks, and it catches edits made outside model-aware tools,
such as scripted restructuring.

### 3. Checks at operation time

The original proposal raises two concerns with validation:

- Validating at save time can change material bindings or light linking that the
  user has just finished working on.
- Validating on each edit can leave stray tags behind, for example after a model
  is reparented and then manually moved back.

Fixing at the operation addresses both.  The hierarchy is corrected as it is
built, so there is nothing for save-time validation to find.  When a tool fixes
the hierarchy as part of an edit, its undo reverts the tagging along with the
edit.  A model-aware reparenting UI can also guide the user toward group targets
for models.

To support this, `UsdNamespaceEditor::CanApplyEdits()` will report, in its
`warnings`, reparents that would drop prims out of model hierarchy.  The check
is cheap.  Model hierarchy is a contiguous prefix of namespace, so a reparent
removes the moved prim and its descendants from the hierarchy when the moved
prim is a model and its new parent is not a group.  No traversal of the subtree
is needed.  An editor can then offer the repair as part of the same edit.

Today these warnings are strings.  We will explore ways to make them
machine-readable so editors can act on them directly.

### 4. Optional: a `ModelGroup` prim type

We'd also like feedback on adding an Xformable `ModelGroup` prim type with a
fallback `kind = "group"`.  A prim's type is usually chosen when the prim is
created, while its kind is a separate authoring step.  So "build the hierarchy
above models out of `ModelGroup` prims" is easier to get right than "remember to
author `kind` on every ancestor of a model".

- It is Xformable, because the groups we see in practice are mostly generic
  transforms, and many of them author xformOps.
- An authored kind overrides the fallback as usual.  Nothing treats a
  `ModelGroup` with a non-group kind as an error.
- Stage population currently ignores fallback kinds, unlike
  `UsdObject::GetMetadata()`.  We consider this an inconsistency to fix, and
  supporting `ModelGroup` requires population to honor fallback kinds from prim
  definitions.  The Core Specification may want to state this explicitly for
  model hierarchy, consistent with prim definitions providing fallbacks for
  prim metadata.
- During the transition, tools should continue to author `kind` on `ModelGroup`
  prims until all relevant runtimes understand the type.
- It does not help when a model is moved under an ordinary `Xform`, so it
  complements the validator and operation-time checks rather than replacing
  them.

### Instancing

Separately, we plan to fix
[#2406](https://github.com/PixarAnimationStudios/OpenUSD/issues/2406) as part
of this work.

## Why Not Change the Population Rule

Model hierarchy is a contiguous prefix of namespace, and it may legitimately end
at prims that are not models: unkinded geometry, materials, lights, skeletal
rigs, or classes under a group.  These are valid structures in production
content today.  The proposed rule cannot tell them apart from broken
hierarchies, and it promotes every unkinded prim in them into model hierarchy.

This flips the default from "not a model unless tagged" to "a model unless
tagged out".  The tagging burden moves from intermediate groups to every
non-model subtree under a group, rather than going away.

It also changes the behavior of existing assets:

- `model` and `group` path-expression predicates match more prims, changing
  light linking and material binding.
- `model:drawMode` and `extentsHint` start taking effect on prims that are newly
  treated as models.
- `UsdPrimIsModel` traversals descend into every non-model subtree under a
  group.
- `IsModel()` changes meaning for existing callers immediately, even if it is
  later deprecated in favor of new names.

Avoiding these differences requires updating existing assets, and it is not
always clear what to author to preserve their current behavior.

It would also require revising the Core Specification, which states that `kind`
values other than `group`, `assembly`, and `component`, including the empty
string, terminate model hierarchy.  The tooling we propose needs no
specification change; the specification already leaves model-hierarchy
validation to implementations.

## Alternatives Considered

**Opt-in propagation.**  Apply the proposed rule only below a prim that opts in,
through new kinds such as `autoGroup` or a separate metadata field.  This limits
who is affected.  However, within an opted-in region the rule is just as broad,
and it gives users two ways to express the same thing: "Should this be an
`assembly` or an `autoAssembly`?"

**Bottom-up promotion.**  Promote an unkinded prim only when a model is found
below it.  This gives exactly the intended semantics, but a prim's flags would
depend on its descendants.  That complicates change processing, payload loading,
population masks, and instancing.

## Open Questions

- Do the helper and operation-time checks address the workflow concerns behind
  the original proposal?
- Would a `ModelGroup` type fit your authoring tools?
