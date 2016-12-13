# Amazon Web Services (AWS)

## Security

Amazon Web Services should be used with multi-factor authentication (MFA) using the Google Authenticator.

## Region

MeTL currently uses the North Virginia region.

## Elastic Compute Cloud (EC2)

See [[Environments]].

## Relational Database Service (RDS)

MeTL uses Aurora which is a MySQL fork.

## Simple Storage Service (S3)

The build server publishes artifacts to `stackable-artifacts`, then target boxes pull and release the selected artifact.

Older items (> 7 days?) are moved to Glacier which is cheaper long-term storage.

## CloudWatch

**Log Groups**
- MeTL_Request
- MeTL_StdErr

Dashboard contains metrics.  Alarms can be set for specific log lines.