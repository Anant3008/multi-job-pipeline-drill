# Pipeline Audit

## `lint`
- **What it should do:** Install dependencies and run the code linter.
- **What is wrong:** Lacks a job timeout, which can cause it to hang indefinitely. It also currently runs in parallel with all other jobs, which is inefficient if it fails early.
- **The fix:** Set `timeout-minutes: 10`. (Will be at the start of the sequence so no `needs` required).

## `unit-tests`
- **What it should do:** Install dependencies and run unit tests.
- **What is wrong:** Runs immediately rather than waiting for linting to pass. Lacks a job timeout.
- **The fix:** Add `needs: lint` to sequence it after linting, and set `timeout-minutes: 15`.

## `build`
- **What it should do:** Build the application and produce artifacts (e.g., `dist/`).
- **What is wrong:** Runs without waiting for linting. The built output `dist/` is not preserved or uploaded, making it unavailable to subsequent jobs. Lacks a job timeout.
- **The fix:** Add `needs: lint`. Add a step to upload the `dist/` folder using `actions/upload-artifact@v4`. Set `timeout-minutes: 20`.

## `integration-tests`
- **What it should do:** Run integration tests on the built artifacts.
- **What is wrong:** Runs in parallel with everything else instead of waiting for the build and unit tests to complete. It attempts to test a build that hasn't been downloaded. Lacks a job timeout.
- **The fix:** Add `needs: [unit-tests, build]`. Add a step to download the `app-build` artifact using `actions/download-artifact@v4` before testing. Set `timeout-minutes: 30`.

## `deploy-staging`
- **What it should do:** Deploy the application to the staging environment.
- **What is wrong:** Executes on all branches instead of only the main branch. Does not wait for integration tests. Lacks a job timeout.
- **The fix:** Add `needs: integration-tests` to ensure tests pass first. Add `if: github.ref == 'refs/heads/main'` to restrict it to the main branch. Set `timeout-minutes: 15`.

## `deploy-production`
- **What it should do:** Deploy the application to the production environment.
- **What is wrong:** Executes on all branches instead of only main. Does not wait for the staging deployment to succeed. Lacks a job timeout.
- **The fix:** Add `needs: deploy-staging` to sequence it after staging. Add `if: github.ref == 'refs/heads/main'` to run only on main. Set `timeout-minutes: 15`.

## `notify`
- **What it should do:** Send a notification about the pipeline status.
- **What is wrong:** Skipped if any upstream jobs fail because it lacks the `if: always()` condition.
- **The fix:** Add `if: always()` so it runs regardless of pipeline failure/success. Add `needs: [deploy-staging, deploy-production]` (or whatever is the end of the pipeline if we want it at the very end, perhaps just needs everything or no needs if it's supposed to just run after previous jobs, but we'll sequence it after deploy jobs).
