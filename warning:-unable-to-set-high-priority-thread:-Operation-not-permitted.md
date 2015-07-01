This warning occurs because genesis does not have permission to set its real-time audio processing threads as high priority. The way to resolve the problem depends on your system.

## Most Linux Distros

> A non-privileged process cannot set the real-time
priority higher than its `RLIMIT_RTPRIO` setting. You can change this
with an "`rtprio`" entry in `/etc/security/limits.conf` (settings are
applied on login, so changes won't affect existing login sessions).

> Privilege is determined by the `CAP_SYS_NICE` capability.

Something like this should go in the config file:

    domain       type    item     value
    @audio       soft    rtprio   100
    @audio       hard    rtprio   100

The `audio` group will have a soft rtprio limit to 100. This assumes your PAM configuration uses pam_limits.

After you ensure your user is in the `audio` group, log out and log in for the settings to take effect.

## NixOS

In your `/etc/nixos/configuration.nix`, have something like this (merge it with your existing config):

```
security.pam.loginLimits =
  [
    { domain = "@audio"; item = "rtprio"; type = "-"; value = "99"; }
  ];
```

And then make sure your user is in the `audio` group (again merge it with your existing config):

```
  users.extraUsers.andy = {
    extraGroups = [ "audio" ];
  };
```

Activate the configuration changes and reboot.