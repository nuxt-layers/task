# Task — UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/capabilities/task/capability-record.md`). Other public interfaces are outside this scoped reconciliation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers in the approved operating scope. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export type ProcessTaskBinding = { requestKey: string; target: ProcessSourceRef; stageRun: ProcessSourceRef; requirement: string;
  definition: ProcessSourceRef; subject: ProcessSourceRef; accountable: ProcessSourceRef; completion: 'reported'|'verified'; due?: string }
export type ProcessTaskOutcome = { task: ProcessSourceRef; binding: ProcessTaskBinding; state: 'draft'|'open'|'inProgress'|'blocked'|'awaitingVerification'|'completed'|'cancelled'|'archived';
  qualification: 'none'|'asserted'|'selfCertified'|'verified'; cycle: number; evidence: readonly ProcessSourceRef[]; withdrawn: boolean; contested: boolean }
export interface ProcessTaskFacet<E> {
  validateTaskDefinition(c: ProcessBindingCall<E>, definition: ProcessSourceRef, qualification: 'reported'|'verified'): Promise<ProcessQualification<{ definition: ProcessSourceRef; eligible: boolean }>>
  requestWork(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { binding: ProcessTaskBinding }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
  getWorkOutcome(c: ProcessBindingCall<E>, i: { task: ProcessSourceRef; binding: ProcessTaskBinding }): Promise<ProcessQualification<ProcessTaskOutcome>>
  withdrawWork(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { task: ProcessSourceRef; binding: ProcessTaskBinding; reasonCode: string }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
}
```

The approved Task design TASK-17 defines requestWork, getWorkOutcome and withdrawWork, permission task.source:request for trusted source only, no HTTP route for these operations. Definition references are validated authorised template/requirement definitions in actual target scope; copy published template values without weakening source requirements. Group or genuine installation only; personal never. For tenant-wide Process only an explicitly qualified Task tenantWorkGroup in the same actual tenant and separately authorised source binding can be selected; unsupported or absent binding refuses. A repeated source owner/scope/requestKey returns original task, differing input refuses; original immutable source binding includes target revision and source completion requirement. Completion reported requires completed with selfCertified or verified, verified requires completed/verified with independent verifier; assertion, cancelled, reopened wrong cycle, withdrawn, contested, stale or unknown never qualifies. Withdrawal of unfinished work cancels it as withdrawn; completed work retains record and withdrawal disposition. A completed outcome is evidence only, not Process progression. Preserve existing UUID facet; this bounded Process source-work target does not claim the entire Task contract is complete.
