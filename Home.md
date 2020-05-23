Welcome to the **userprotect** wiki!

This module provides various editing protections for users. The protections can be specific to a user, or applied to all users in a role. The following protections are supported:

 - Username
 - E-mail address
 - Password
 - Status changes
 - Roles
 - Cancellation
 - OpenID identities (both adding and deleting)
 - All edits (any accessed via user/X/edit)

When a protection is enabled for a specified user (or the protection is enabled because the user belongs to a role that has the protection), it prevents the editing operation in question that anyone might try to perform on the user -- unless an administrator who is permitted to bypass the protection is editing the specified user. The module will protect fields by disabling them at user/X/edit.

User administrators may be configured to bypass specified protections, on either a global or per-administrator basis.

These protections are valid both when trying to edit the user directly from their user/X/edit page, or using the mass user editing operations.

The module also provides protection at the paths user/X/edit and user/X/cancel, should anyone try to visit those paths directly.

Note: this module is compatible with the RoleAssign module.

## Settings

At the User protect settings page, you'll find the settings for the module. When the module is initially enabled, the default settings are such:

 - User administrators don't bypass any protections.
 - The root user specifically bypasses all protections.
 - The anonymous user (uid 0) is protected from all edits, cancellation and OpenID operations.
 - The root user (uid 1) is protected from the cancellation operation.
 - All role protections are disabled.
 - The 'change own e-mail', 'change own password', 'change own openid' and 'edit own account' permissions are enabled for authenticated users in the User protect permissions settings.

Important note: In order to protect a user from cancellation (by visiting user/X/cancel directly) and/or OpenID edits (by visiting user/X/openid directly), you must enable the 'cancel' and/or 'openid' protection specifically. Enabling 'all account edits' does not enable these protections!

Also note that this module only provides protection against actions via the website interface -- operations that a module takes directly are not protected! This module should play well with other contributed modules, but there is no guarantee that all protections will remain intact if you install modules outside of the drupal core installation.

## Adding protections for a single user

This is done at per-user protections. Any time a user is added for protection, they will initially receive the default protections.

## Adding protections for roles

This is done at role-based protections. Be cautious about adding protections by role, or you can lock out users from things unintentionally!

In particular, note the if you enable role protections for a specific role, and you have no bypasses enabled, you've effectively locked out any role editing for that role by anybody, unless you come back to the settings page and disable the role protection!
Adding administrator bypass rules

One of the more powerful features of the module is administrator bypass. Any user that has been granted the 'administer users' permission can be configured to bypass any protection, either via the default administrator bypass settings, or via a per-administrator setting. If a bypass is enabled for a user administrator, they will be given editing rights on that protection regardless if it is enabled for a single user or an entire role.

Note that the per-administrator bypass settings override the default bypass settings.

## Default protection settings

Set the default protections for newly protected users. In addition, you can enable the auto-protect feature, which will automatically add the default protections to any newly created user accounts, and set default bypass options for all user administrators.

## How the module determines a protection

In order to properly use User protect, it's important to understand how the module determines if a specified field is to be protected. Here is the basic logic:

 - If the current user is a user administrator, check if it has per-administrator bypass settings. If so, then check to see if it is allowed to bypass the protection. If so, then stop the checks and allow editing of the field.
 - If not, then if the current user is a user administrator, check if the default administrator bypass is enabled for the protection in question. If so, then stop the checks and allow editing of the field.
 - If not, check if the user is editing its own account. If so, determine the protections for e-mail, password, and openid by examining the userprotect permissions for 'change own e-mail', 'change own password' and 'change own openid', then continue with the rest of the checks below.
 - If not, check if the protection is set for the individual user being edited. If so, then stop the checks here, and prevent editing of the field (this effectively means that individual protections override role protections).
 - If not, then examine all the roles for the user being edited. If any of those roles have the protection enabled, then prevent editing of the field.
 - If not, then allow the field to be edited.
