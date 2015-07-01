This warning occurs because genesis does not have permission to set its real-time audio processing threads as high priority. The way to resolve the problem depends on your system.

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