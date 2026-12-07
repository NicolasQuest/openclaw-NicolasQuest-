---
name: list-4geeks-projects
description: List the projects assigned to Nico in 4Geeks, with current submission/review status. Use when Nico asks for his assigned projects or their status.
---

# List assigned 4Geeks projects

Fetch Nico's assigned tasks from the BreatheCode API and present only PROJECT tasks with a concise status.

## Configuration and safety
- Base URL: `https://breathecode.herokuapp.com`.
- Read `TOKEN_4GEEKS` only from the authorized 4Geeks `.env` configuration: inspect only the exact `TOKEN_4GEEKS=...` assignment needed; do not read other variables or file contents. Keep it only in memory for the request; never reveal, log, copy elsewhere, or include it in URLs.
- Use read-only `GET` requests only. Do not update, deliver, submit, or change assignments.
- Do not expose unrelated personal profile details.

## Procedure
1. Obtain `TOKEN_4GEEKS` from the authorized 4Geeks `.env` file as described above. If unavailable or empty, stop and report that without revealing its value.
2. Request `GET /v1/assignment/user/me/task?task_type=PROJECT&limit=100&offset=0` from the configured base URL, with `Authorization: Token <TOKEN_4GEEKS>` and `Accept: application/json`. Do not follow redirects to a different host. Make no automatic retries.
3. If the response indicates more pages (for example, a full page of 100 and pagination metadata), fetch subsequent pages with increasing `offset`, one request per page, until complete. If pagination shape is unclear or an error occurs, stop and report incomplete results rather than guessing.
4. Parse the task list and include one entry per project task, using the project/task title and available cohort or due-date context only when helpful. Do not call detail endpoints unless Nico specifically asks for details.
5. Map task status without conflating submitted with reviewed:
   - `PENDING` → Pendiente.
   - `DONE` → Entregado (submitted/completed by student, awaiting or not yet recorded as review).
   - `APPROVED` → Calificado: aprobado.
   - `REJECTED` → Calificado: requiere correcciones.
   - Unknown/missing status → report the raw status or “Estado no indicado”; do not infer.
6. Return a Spanish list, one line per project. If no project tasks are returned, say none were found in this response. Never include response data unrelated to the list.

## Completion criterion
Every returned PROJECT task is listed once with its status derived from the API, or the response clearly states that the lookup was incomplete/failed. No write actions are performed.