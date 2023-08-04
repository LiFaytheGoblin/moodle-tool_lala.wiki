"Let(')s audit Learning Analytics" (LaLA) secures its features and data against unauthorized use and access. The following measures have been taken to ensure security:
- For any plugin interaction, require that users are logged in.
- For viewing the plugin page, require that users have the capability `tool/laaudit:viewpagecontent`.
- For creating a new model version, require that users have the capability `tool/laaudit:createmodelversion` and that the session key is transmitted.
- For downloading evidence, require that users have the capability `tool/laaudit:downloadevidence`.
- Allow admins to [assign users the role](https://docs.moodle.org/402/en/Assign_roles) of "auditor". This role has all three [capabilities](https://docs.moodle.org/402/en/Permissions) listed above, but no more, and thus enables external audits of Moodle LA models.

The implementation of these features is explained in more detail at [Architecture](Architecture#security-components).