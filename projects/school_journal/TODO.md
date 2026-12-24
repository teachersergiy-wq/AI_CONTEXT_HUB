# TODO — School Journal

## Open after 2026-12-24
- [ ] Show lessons outside the weekly schedule on "Today" and in the week view, marked as outside the schedule (includes extra and substitution lessons without a matching entry). Task card not written.
- [ ] Owner: browser check of the week view (T-075) on a computer and at 360 px.
- [ ] Extend the demo term and schedule entry (they end on 2026-12-24).

## Earlier list (parts are outdated; check CURRENT_STATE and TASKS)

- [x] DATA_CONTRACT ACCEPTED.
- [x] T-005 Supabase Free project created (`jhvlgjjpwtxpxmshdqza`, `eu-west-2`).
- [x] T-020 merged to `main` (PR #1).
- [x] Core schema + `save_lesson_record` RPC applied to live Supabase.
- [x] `v_lesson_window` migration applied (history version `20261101195655`); `security_invoker=true` verified.
- [x] Synthetic seed present and reverified: 6 behavior marks, 2 subjects, class 8-А, 10 fictional students. No repeat seed execution needed.
- [x] `handle_new_user` migration applied (history version `20261101201315`); enabled Auth trigger creates profile with role `teacher`.
- [x] Owner Auth account created through Dashboard invitation; email confirmed, sign-in and password credential verified; trigger-created profile exists and exact matching profile promoted to `owner` (2026-11-01).
- [ ] **T-007 (P0, BLOCKED):** disable public signup in Supabase Auth after Dashboard sign-in; setting not changed or verified yet.
- [ ] Correct Supabase Auth `Site URL` and Redirect URLs after T-006 selects/deploys the actual free PWA host; invite link currently redirects browser to `localhost` even though Auth registration succeeded.
- [ ] **Security remediation (priority):** Grok to restrict helper/RPC/trigger function EXECUTE, table/view/sequence/default privileges; fix mutable search_path; set explicit least-privilege RLS policy role targets. Security Advisor now also flags `handle_new_user()` as SECURITY DEFINER executable by anon/authenticated.
- [ ] Review view grants: `anon` currently has effective SELECT on `v_lesson_window` due broad default ACLs, despite its explicit GRANT being for authenticated.
- [ ] T-023 RLS matrix: owner, two distinct teachers, anon; verify cross-class/journal isolation and CRUD behavior.
- [ ] Verify actual Data API HTTP access after grants/policies are corrected.
- [ ] Add synthetic journal/lesson/record fixtures and verify non-empty `v_lesson_window` output only for authorized teacher; no real student data.
- [ ] Review performance findings: 2 unindexed foreign keys, 6 RLS init-plan warnings, 25 multiple-permissive-policy warnings; reassess 10 unused-index INFO findings after workload exists.
- [ ] Review/merge T-023 docs PR; choose free keep-alive approach (T-006).
- [ ] Define free backup/export cadence (T-043).
- [x] **T-008:** GitHub secret scanning and push protection enabled; `main` requires PRs and forbids force pushes (VERIFIED 2026-11-08).
- [ ] T-006 free PWA hosting.
- [ ] App MVP (ChatGPT) after contract + DB stable and security dependencies accepted.
