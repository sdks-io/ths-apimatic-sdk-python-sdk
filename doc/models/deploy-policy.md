
# Deploy Policy

Define the policy to follow while importing TML in the ThoughtSpot environment. Use “ALL_OR_NONE” to cancel the deployment of all ThoughtSpot objects if at least one of them fails to import. Use “Partial” to import ThoughtSpot objects that validate successfully even if other objects in the same deploy operations fail to import.

*This model accepts additional fields of type Any.*

## Enumeration

`DeployPolicy`

## Fields

| Name |
|  --- |
| `ALL_OR_NONE` |
| `PARTIAL` |
| `VALIDATE_ONLY` |

