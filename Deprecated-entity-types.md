As part of extending the supportability and standardization, few of the existing entity types and their associated query-level field methods are deprecated. 
It is recommended to start using the latest GraphQL types in favour of extensibility and support.

| Deprecated entity type   | New entity type                   |
|--------------------------|-----------------------------------|
| _webApiServices_         | use **_services_** instead        |
| _soapServices_           | use **_services_** instead        |
| _internalWebApiServices_ | use **_services_** instead        |
| _internalSoapServices_   | use **_services_** instead        |
| _policyFragments_        | use **_policies_** instead        |
| _globalPolicies_         | use **_policies_** instead        |
| _backgroundTaskPolicies_ | use **_policies_** instead        |
| _fips_                   | use **_federatedIdps_** instead   |
| _fipUsers_               | use **_federatedUsers_** instead  |
| _fipGroups_              | use **_federatedGroups_** instead |
| _ldaps_                  | use **_ldapIdps_** instead        |

> [!NOTE]
> Bundles with the deprecated entity types can be revised using the **revise** operation.
> 
> Previous support for LDAP-based IDP configurations is partial, hence it is recommended to re-export them again.
>
