# Group Management

Question from @ulshamim (Indidvual group for indvidual admin user #66)

We're using Cartalyst/Sentry for user management, for the full documentation, you can visit https://cartalyst.com/manual/sentry/2.1

The Group model consists of 2 parts: name and permission.

If you look at the default groups created, you should see:
1. name: Admin, permission: admin = 1
2. name: User, permission: user = 1

For the Redminportal admin page, we're only allowing users with permission 'admin = 1' to access it, if you look at app/filters.php, look for Route::filter('auth.member') at line 69, we're checking if user has that permission with this code:

```
if ( $user->hasAccess('admin') )
```
Read: https://cartalyst.com/manual/sentry/2.1#hasaccess-permission

If you need multiple groups with permission 'admin = 1', you can simply create more groups with different names.

For example, I have 2 groups with names "Admin_Super" and "Admin_Moderator", I can then use the following codes to decide what to show them:

```
// Find the Administrator group
$admin_super = Sentry::findGroupByName('Admin_Super');
$admin_moderator = Sentry::findGroupByName('Admin_Moderator');

// Check if the user is in the administrator group
if ($user->inGroup($admin_super))
{
    // User is in Admin_Super group
}
else if ($user->inGroup($admin_moderator))
{
    // User is in Admin_Moderator group
}
else
{
    // User is not in both Administrator groups
}
```
Read: https://cartalyst.com/manual/sentry/2.1#ingroup-group