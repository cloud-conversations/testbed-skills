# Failures

Find the error message in the first table. If no row matches it, use the HTTP code in the second.

## Known errors

| Sign | Cause | Next |
|---|---|---|
| Lease create fails with "Not enough hosts available" or "Not enough resources available" (HTTP 500) | No free hardware for the lease's dates | Ask the user to change the dates, site or hardware |
| Lease create fails with "Not enough floating IPs available" (HTTP 500) | No floating IP to reserve | Make the lease without one and obtain an ad-hoc floating IP (keep track of it to clean it up later) |
| Lease create fails with "would spend", "expiration date" or "not permitted to reserve GPU nodes" (HTTP 403) | The project's allocation doesn't cover the lease | Stop. Tell the user. |
| Lease create fails with "Lease duration of" or "exceeds retirement date" (HTTP 403) | The lease is too long, or ends after the site retires | Ask the user to shorten the lease or change the site |
| Lease update fails with "Lease can only be extended within" (HTTP 403) | The lease is too far from its end to extend | Extend it again closer to its end |
| "quota", "Quota exceeded" or "overLimit" (HTTP 403, 409 or 413) | The project's quota is used up | Stop. Tell the user. |
| Lease goes to ERROR | The lease failed | Make a new lease for the same hardware |
| Lease is ACTIVE and `degraded`, or its compute reservation is `error` | The lease has no host to boot on | Make a new lease for the same hardware |
| Instance goes to ERROR with "No valid host" | Nova found no host for the reservation | Check that the hint is the reservation ID and the lease is ACTIVE, then boot again. If that fails, make a new lease for the same hardware. |
| Instance goes to ERROR with "Exhausted all hosts" or "Failed to prepare to deploy" | The build failed on every host tried | Boot again on the same lease. If that fails, make a new lease for the same hardware. |
| "No more IP addresses" or "Unable to find any IP address" | The network has no free addresses | Stop. Tell the user. |
| SSH refused just after boot | The instance is still starting | Connect again for up to 10 minutes. Then tell the user. |
| A download fails during the install | A temporary network fault | Run the install again |

## Other errors

| HTTP code | Cause | Next |
|---|---|---|
| 400 | The request is wrong | Fix the request. Ask the user before changing anything they chose. |
| 401 | The login is missing or has expired | Stop. Ask the user to log in again. |
| 403 | The login may not do this in the project | Stop. Tell the user. |
| 404 | Nothing with that name or ID exists at this site | Check the site and the ID |
| 409 | The request conflicts with the resource's current state | Wait for the resource to finish changing, then try again |
| 5xx, or a timeout | A fault at the site | Try the same call again. If it fails the same way twice, tell the user. |

## When to retry, change the request, or stop

Retry the same request after a reserved host fails to deploy, a timeout, a temporary site fault, or a failed download. Reuse the failed attempt's lease, instance and floating IP if they still exist. If booting on the same lease keeps failing, make a new lease for the same hardware. Don't change the hardware without asking the user.

Ask the user to change the request if the hardware isn't free for the lease's dates, or an image or package doesn't exist. If the install fails, list every package or step that failed. Leave out the ones skipped because one they need failed.

Stop if the keypair doesn't exist at the site, the quota is used up, or Chameleon can't provide what was asked. Tell the user why.

Every new lease spends the user's allocation. Offer teardown after every build, whether it worked or not.
