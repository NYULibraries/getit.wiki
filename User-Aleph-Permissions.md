GetIt allows users to [request Aleph holdings](Holding-Requests).
In most cases, GetIt needs the user's Aleph permissions in order to determine if the user is authorized to request the item in question.

## Retrieving Aleph Permissions
GetIt leverages Aleph's [`bor-auth`](https://github.com/scotdalton/exlibris-aleph/blob/master/lib/exlibris/aleph/xservice/bor_auth.rb)
X-Service to retrieve the
[user's permissions for a holding's ADM and sub-library](https://github.com/NYULibraries/getit/blob/master/app/helpers/holding_request_authorizer.rb#L88).
The key permissions are `:hold_permission` and `:hold_on_shelf` for determining if a user can place a hold and place a hold on an available item.

## Troubleshooting
Sometimes users who should be able to request items can't.
Below are some of the things that could cause the problem and ways to fix it.

### Borrower Status vs User Permissions
GetIt leverages the user's borrower status (aleph tab 31) to determine available pickup locations for a request,
but it doesn't use it to determine whether the user is authorized to request the item.
Instead, it uses the actual sub library permissions for the user. In Aleph, the user's borrower
status permissions for a sub library and actual permissions for a sub library can be out of sync (tab 16).
If you're seeing unexpected _request-abilities_, this could be your culprit.

### Permission Caching
Another culprit could be caching.
For performance reasons, a user's Aleph permissions are cached for a week before being refreshed from Aleph.
If you need the permissions updated _stat_, see below.

### Refreshing Cached Aleph Permissions
Unfortunately there is not yet an admin interface for refreshing a user's Aleph permissions.
Please contact web services and they'll be happy to help.

### Find and Refresh Permissions
The following code is for web services staff:

    # Start up the rails console
    bundle exec rails production console
    # Fid the user
    user = User.find_by_username("#{(net_id || aleph_id)}")
    # Show user's Aleph permissions for a specific sub library
    p user.user_attributes[:aleph_permissions]["#{sub_library}"]
    # Set Aleph permissions to nil to force them to be reloaded from Aleph
    user.user_attributes[:aleph_permission] = nil
    # Make sure to save it to the DB.
    user.save
    