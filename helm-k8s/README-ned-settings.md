# NED settings details
----------------------

  This NED is equipped with a number of runtime configuration options "NED settings" allowing for
  customization by the end user. All options are configurable using the NSO API for NED settings.
  Most NED settings can be configured globally, per device profile or per device instance in the
  following locations:

  global
    /ncs:devices/global-settings/ned-settings/helm-k8s/
  profile
    /ncs:devices/ncs:profiles/profile:<name>/ned-settings/helm-k8s/
  device
    /ncs:/device/devices/device:<name>/ned-settings/helm-k8s/

  Profiles setting overrides global-settings and device settings override profile settings,
  hence the narrowest scope of the setting is used by the device.

  If user changes a ned-setting, then user must reconnect to the device, i.e.
  disconnect and connect in order for the new setting to take effect.

  From the NSO CLI the device instance NED settings for this NED are available under:

   ```
   # config
   # devices device dev-1 ned-settings helm-k8s

   Press TAB to see all the NED settings.

   ```


# Table of contents
-------------------

  ```
  1. ned-settings helm-k8s
  2. logger
  3. config
     3.1. namespace
  4. live-status
  ```


# 1. ned-settings helm-k8s
--------------------------


# 2. ned-settings helm-k8s logger
---------------------------------

  Settings for controlling logs generated.


    - logger level <enum> (default info)

      Set level of logging.

      error    - error.

      info     - info.

      verbose  - verbose.

      debug    - debug.


    - logger java <true|false> (default true)

      Toggle logs to be added to ncs-java-vm.log.


# 3. ned-settings helm-k8s config
---------------------------------

  Settings for reading Helm configuration.


    - config local-charts-folder <string>

      Directory containing unpacked Helm charts and/or packaged .tgz charts.
      Different versions of a chart are listed separately. Unreadable charts and
      duplicate copies of the same name and version are skipped with a warning.
      When unset, only configured Helm repositories are read.


## 3.1. ned-settings helm-k8s config namespace
----------------------------------------------

  Limits release discovery to the named namespaces, including live status.
  With no entries, the NED uses the deprecated allowed-namespaces setting
  if configured, or discovers releases across all namespaces otherwise.

    - config namespace <name> <selectors>

      - name <string>

        Namespace to pass to Helm. A namespace with no selectors includes
        all its releases.

      - selectors <string> (default )

        Helm label requirements for releases in this namespace. The NED
        combines nonempty entries with commas so a release must match all
        requirements. For example, nso.cisco.com/owner=nso together with
        nso.cisco.com/source=local selects locally sourced NED releases.
        An empty list applies no label filter. Selectors apply to sync-from
        deployment discovery. Live status uses the namespace allowlist
        alone. Helm evaluates labels already present on the release.
        The NED sets owner=nso and source=local or source=repo when it
        installs or upgrades a release


# 4. ned-settings helm-k8s live-status
--------------------------------------


    - live-status time-to-live <uint32> (default 30)

      Live-status cache lifetime in seconds.


