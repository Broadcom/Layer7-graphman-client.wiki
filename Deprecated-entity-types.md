As part of extending the supportability and standardization, few of the existing entity types and their associated query-level field methods are deprecated. 
It is recommended to start using the latest GraphQL types in favour of extensibility and support.

| Deprecated entity type   | New entity type                                                    | Deprecated since (Gateway release) |
|--------------------------|--------------------------------------------------------------------|------------------------------------|
| _webApiServices_         | use **_services_** instead                                         | v11.1.1                            |
| _soapServices_           | use **_services_** instead                                         | v11.1.1                            |
| _internalWebApiServices_ | use **_services_** instead                                         | v11.1.1                            |
| _internalSoapServices_   | use **_services_** instead                                         | v11.1.1                            |
| _policyFragments_        | use **_policies_** instead                                         | v11.1.1                            |
| _globalPolicies_         | use **_policies_** instead                                         | v11.1.1                            |
| _backgroundTaskPolicies_ | use **_policies_** instead                                         | v11.1.1                            |
| _fips_                   | use **_identityProviders_** instead                                | v11.1.1                            |
| _fipUsers_               | use **_identityUsers_** instead                                    | v11.1.1                            |
| _fipGroups_              | use **_identityGroups_** instead                                   | v11.1.1                            |
| _ldaps_                  | use **_identityProviders_** instead                                | v11.1.1                            |
| _internalSchemas_        | use **_globalResources_** instead                                  | v11.2.1                            |
| _internalDtds_           | use **_globalResources_** instead                                  | v11.2.1                            |
| _schemas_                | use **_globalResources_** instead                                  | v11.2.2                            |
| _dtds_                   | use **_globalResources_** instead                                  | v11.2.2                            |
| _administrativeUserAccountProperties_ | use **_globalConfigs_** instead                       | v11.2.2                            |
| _defaultHttpProxyConfigurations_      | use **_globalConfigs_** instead                       | v11.2.2                            |
| _serviceResolutionConfigs_            | use **_globalConfigs_** instead                       | v11.2.2                            |
| _policyBackedIdps_       | use **_identityProviders_** instead                                | v11.2.2                            |
| _simpleLdapIdps_         | use **_identityProviders_** instead                                | v11.2.2                            |
| _federatedIdps_          | use **_identityProviders_** instead                                | v11.2.2                            |
| _ldapIdps_               | use **_identityProviders_** instead                                | v11.2.2                            |
| _internalIdps_           | use **_identityProviders_** instead                                | v11.2.2                            |
| _federatedUsers_         | use **_identityUsers_** instead                                    | v11.2.2                            |
| _internalUsers_          | use **_identityUsers_** instead                                    | v11.2.2                            |
| _federatedGroups_        | use **_identityGroups_** instead                                   | v11.2.2                            |
| _internalGroups_         | use **_identityGroups_** instead                                   | v11.2.2                            |



> [!NOTE]
> Bundles with the deprecated entity types can be revised using the **revise** operation.
> 
> Previous support for LDAP-based IDP configurations is partial, hence it is recommended to re-export them again.
> From v11.2.2, the identity entity types in bundles are replaced by the provider-type agnostic _identityProviders_, _identityUsers_ and _identityGroups_.

