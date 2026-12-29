<h1>Adding Attributes to Users in Our Okta Environment </h1>
This tutorial outlines the process of how to add attributes to our users profiles in our Okta
environment.<br />
<h2>Environments and Technologies Used</h2>
- Okta
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Attributes Added for Users</h2>
<p>
<img width="935" height="406" alt="Screenshot 2026-06-25 170432" src="https://github.com/user-attachments/assets/df089b0a-9ccf-4718-98c0-5d501c08e259" 
 />
</p>
<p>
Attributes added for Amy Adams (one out of several users, can show more if requested).


---

## Security objective and validation plan

**Okta identity profile attributes.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Profile attributes added to a lab identity. The public rendered README contains 1 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Add field mapping, source of truth and missing attribute validation.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Compare department and manager values to authoritative test data; review blanks.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
