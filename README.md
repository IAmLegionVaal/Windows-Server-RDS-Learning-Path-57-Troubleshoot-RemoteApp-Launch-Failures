# Windows Server RDS Learning Path 57 — Troubleshoot RemoteApp Launch Failures

**Level:** Expert · **Module:** 57/70

## Goal
Diagnose why a published RemoteApp does not appear or start for an approved user.

## Procedure
1. Confirm the program is published in the intended collection.
2. Verify its alias, display name, executable location, and collection assignment.
3. Test the application locally on the Session Host as a standard lab user.
4. Confirm the user belongs to the collection's approved group.
5. Refresh the RemoteApp feed or RD Web page on CL01.
6. Compare the result with launching the same application inside a full desktop session.
7. Review the relevant client, application, and RDS event logs.
8. Correct the identified publication or application dependency and retest.

```powershell
Get-RDRemoteApp -CollectionName 'RDS-Lab-Desktop' `
  -ConnectionBroker 'RDS01.corp.lab'
Get-RDSessionCollectionConfiguration -CollectionName 'RDS-Lab-Desktop' `
  -ConnectionBroker 'RDS01.corp.lab'
Get-RDUserSession -ConnectionBroker 'RDS01.corp.lab'
```

## Evidence
Store publication properties, local application test, user/group scope, feed screenshot, sanitized event summary, root cause, corrective action, and successful post-fix launch under `evidence/`.

## Troubleshooting
When a full desktop works but RemoteApp does not, focus on the publication, application location, user permissions, and client feed refresh.

## Security
Do not grant unnecessary administrator access to make an application start. Correct the package, application settings, or file permissions.

## Rollback
Restore the previous publication or remove only the disposable RemoteApp entry.

## Next
`Windows-Server-RDS-Learning-Path-58-Troubleshoot-RDS-Certificate-Warnings`
