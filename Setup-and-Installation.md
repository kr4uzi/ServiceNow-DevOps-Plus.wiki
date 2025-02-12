As an admin, simply fork and then import the repository.\
Note: You need to **re-login** after installation to get access to all features because the app is scoped administrated (see section below).

In order to use any of the DevOps+ features, the following conditions need to apply:
* The desired feature is enabled via preferences (see the feature overview page)
* You need to have the devops_user role (inherited via devops_admin - why itself is inherited by the admin role)

## Scoped Administration (optional)
The DevOps+ Scoped App is technically "scoped administrated", meaning if you remove the admin > devops_admin inheritance, you can effectively **hide** the app from regular Admins and control the users of the app.

If you like to use this feature, delete the following artefact: /nav_to.do?uri=sys_user_role_contains.do?sys_id=a537f22797576110d70ef207f053af28

Afterwards users and admins of the app can be controlled via _DevOps+ > Admins_ and _DevOps+ > Users_.
<img width="810" alt="image" src="https://github.com/kr4uzi/ServiceNow-DevOps-Plus/assets/5402583/84bdc693-be6a-41bd-ba20-6026e7864d0b">\
Note: By default, you need two admins at all times. This count can be modified by the property _x_424426_devops.min_admin_count_
