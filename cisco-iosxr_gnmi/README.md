# Table of contents
-------------------

  ```
  1. General
     1.1 Extract the NED package
     1.2 Install the NED package
         1.2.1 Local install
         1.2.2 System install
     1.3 Configure the NED in NSO
  2. Optional debug and trace setup
  3. Dependencies
  4. Sample device configuration
  5. Built in RPC actions
     5.1. rpc clean-package
     5.2. rpc export-package
     5.3. rpc get-modules
     5.4. rpc list-modules
     5.5. rpc list-profiles
     5.6. rpc rebuild-package
     5.7. rpc show-default-local-dir
     5.8. rpc show-loaded-schema
     5.9. rpc xpath-trace-analyzer
     5.7. live-status exec any
     5.8. live-status exec gnoi
  6. Built in live-status show
  7. Limitations
  8. How to report NED issues and feature requests
  9. How to rebuild a NED
  10. Using the NED for Telemetry
  11. Using the NED feature load-native-config
  ```


# 1. General
------------

  This document describes the cisco-iosxr_gnmi NED.

  This NED can be used together with Cisco IOSXR devices with gNMI support enabled.

  It has been successfully tested with the following devices:
    - Cisco IOSXR version 7.8.2 and 7.10.1

  IMPORTANT:
  This NED is delivered without any of the device YANG models bundled to the NED package.

  It is required to download the YANG files separately and rebuild the NED package before the NED is
  fully operational. See the README-rebuild.md for further information.

  The recommended way to do this is by following the steps below:

   1. Install and setup the NED. See chapter 1.1 to 1.3
   2. Download the YANG models. See chapter 1.1 in README-rebuild.md for the recommended method (alternatives are described in
      README-rebuild.md chapter 2 and 3).
   3. Rebuild the NED. See chapter 1.3 in README-rebuild.md (an alternative with a custom NED-ID is described in README-rebuild.md chapter 4).
   4. Reload the NED in NSO. See chapter 1.4 in README-rebuild.md

  Additional README files bundled with this NED package
  ```
  +---------------------------+------------------------------------------------------------------------------+
  | Name                      | Info                                                                         |
  +---------------------------+------------------------------------------------------------------------------+
  | README-ned-settings.md    | Information about all run time settings supported by this NED.               |
  |                           |                                                                              |
  | README-rebuild.md         | Detailed instructions on how to download the device YANG models and          |
  |                           | rebuilding the NED with them.                                                |
  +---------------------------+------------------------------------------------------------------------------+
  ```

  Common NED Features
  ```
  +---------------------------+-----------+------------------------------------------------------------------+
  | Feature                   | Supported | Info                                                             |
  +---------------------------+-----------+------------------------------------------------------------------+
  | netsim                    | no        |                                                                  |
  |                           |           |                                                                  |
  | check-sync                | yes       | Trans-id calculatation by fetching latest commit-id from XR      |
  |                           |           | device is enabled by default. Simple trans-id from config hash   |
  |                           |           | also supported                                                   |
  |                           |           |                                                                  |
  | partial-sync-from         | yes       |                                                                  |
  |                           |           |                                                                  |
  | live-status actions       | yes       | The exec any get action as well as some gNOI commands are        |
  |                           |           | supported.                                                       |
  |                           |           |                                                                  |
  | live-status show          | yes       |                                                                  |
  |                           |           |                                                                  |
  | load-native-config        | yes       | The config must be properly formated as a gNMI SetRequest. See   |
  |                           |           | section 9 for more info.                                         |
  +---------------------------+-----------+------------------------------------------------------------------+
  ```

  Verified target systems
  ```
  +---------------------------+-----------------+--------+---------------------------------------------------+
  | Model                     | Version         | OS     | Info                                              |
  +---------------------------+-----------------+--------+---------------------------------------------------+
  | Cisco IOSXR               | v24.3.1         | IOS XR |                                                   |
  |                           |                 |        |                                                   |
  | Cisco IOSXR               | v7.11.2         | IOS XR |                                                   |
  +---------------------------+-----------------+--------+---------------------------------------------------+
  ```

  NOTE: The NED is not limited to the versions and models listed above and may support additional
  versions or models. Please try the NED with your target version and model. To request support for
  additional configuration features or use cases, contact Cisco Support and follow the process
  described in Section 8.

  Verified YANG model bundles
  ```
  +---------------------------+-----------------+------------------------------------------------------------+
  | Bundle                    | Version         | Info                                                       |
  +---------------------------+-----------------+------------------------------------------------------------+
  | Cisco IOS XR              | 7.11.2          |                                                            |
  |                           |                 |                                                            |
  | OpenConfig                | 1.3.0           |                                                            |
  |                           |                 |                                                            |
  | Cisco IOS XR              | 24.3.1          |                                                            |
  |                           |                 |                                                            |
  | OpenConfig                | 3.0.0           |                                                            |
  +---------------------------+-----------------+------------------------------------------------------------+
  ```


## 1.1 Extract the NED package
------------------------------

  It is assumed the NED package `ncs-<NSO version>-cisco-iosxr_gnmi-<NED version>.signed.bin` has already
  been downloaded from software.cisco.com.

  In this instruction the following example settings will be used:

  - NSO version: 6.0
  - NED version: 1.0.1
  - NED package downloaded to: /tmp/ned-package-store

  1. Extract the NED package and verify its signature:

      ```
      > cd /tmp/ned-package-store
      > chmod u+x ncs-6.0-cisco-iosxr_gnmi-1.0.1.signed.bin
      > ./ncs-6.0-cisco-iosxr_gnmi-1.0.1.signed.bin
      ```

  2. In case the signature can not be verified (for instance if no internet connection),
     do as below instead:

      ```
      > ./ncs-6.0-cisco-iosxr_gnmi-1.0.1.signed.bin --skip-verification
      ```

  3. The result of the extraction shall be a tar.gz file with the same name as the .bin file:

      ```
      > ls *.tar.gz
      ncs-6.0-cisco-iosxr_gnmi-1.0.1.tar.gz
      ```


## 1.2 Install the NED package
------------------------------

  There are two alternative ways to install this NED package.
  Which one to use depends on how NSO itself is setup.

  In the instructions below the following example settings will be used:

  - NSO version: 6.0
  - NED version: 1.0.1
  - NED download directory: /tmp/ned-package-store
  - NSO run time directory: ~/nso-lab-rundir

  A prerequisite is to set the environment variable NSO_RUNDIR to point at the NSO run time directory:

  ```
  > export NSO_RUNDIR=~/nso-lab-rundir
  ```

  **IMPORTANT:**

  This NED is delivered as a "skeleton" package that does not include bundled device YANG models. It must be rebuilt with the appropriate YANG models before it can be used.

  **Rebuild Procedure:**
   - The rebuild process (documented in README-rebuild.md) should be performed in a **lab/local environment**.
   - Use a **local install** of the NED for the build process; do not use a "system install" as those are intended for production deployments.
   - The NED package must be **extracted into a directory structure** prior to the build. Attempting to install the raw tarball directly will not succeed.


  **Deployment:**
  Once the NED has been rebuilt and exported as one or more customized .tar.gz packages, these resulting artifacts can be deployed using standard "system install" methods in your NSO environment.


### 1.2.1 Local install
-----------------------

  This section describes how to install a NED package on a locally installed NSO
  (see "NSO Local Install" in the NSO Installation guide).

  It is assumed the NED package has been been unpacked to a tar.gz file as described in 1.1.

  1. Untar the tar.gz file. This creates a new sub-directory named:
     `cisco-iosxr_gnmi-<NED major digit>.<NED minor digit>`:

     ```
     > tar xfz ncs-6.0-cisco-iosxr_gnmi-1.0.1.tar.gz
     > ls -d */
     cisco-iosxr_gnmi-gen-1.0
     ```

  2. Install the NED into NSO, using the ncs-setup tool:

     ```
     > ncs-setup --package cisco-iosxr_gnmi-gen-1.0 --dest $NSO_RUNDIR
     ```

  3. Open a NSO CLI session and load the new NED package like below:

     ```
     > ncs_cli -C -u admin
     admin@ncs# packages reload
     reload-result {
         package cisco-iosxr_gnmi-gen-1.0
         result true
     }
     ```

  Alternatively the tar.gz file can be installed directly into NSO. Then skip steps 1 and 2 and do like
  below instead:

  ```
    > ncs-setup --package ncs-6.0-cisco-iosxr_gnmi-1.0.1.tar.gz --dest $NSO_RUNDIR
    > ncs_cli -C -u admin
    admin@ncs# packages reload
    reload-result {
      package cisco-iosxr_gnmi-gen-1.0
      result true
   }
  ```

  Set the environment variable NED_ROOT_DIR to point at the NSO NED package:

  ```
  > export NED_ROOT_DIR=$NSO_RUNDIR/packages/cisco-iosxr_gnmi-gen-1.0
  ```


### 1.2.2 System install
------------------------

  This section describes how to install a NED package on a system installed NSO (see "NSO System
  Install" in the NSO Installation Guide).

  It is assumed the NED package has been been unpacked to a tar.gz file as described in 1.1.

  1. Do a NSO backup before installing the new NED package:

     ```
     > $NCS_DIR/bin/ncs-backup
     ```

  2. Start a NSO CLI session and fetch the NED package:

     ```
     > ncs_cli -C -u admin
     admin@ncs# software packages fetch package-from-file \
               /tmp/ned-package-store/ncs-6.0-cisco-iosxr_gnmi-1.0.tar.gz
     admin@ncs# software packages list
     package {
      name ncs-6.0-cisco-iosxr_gnmi-1.0.tar.gz
      installable
     }
     ```

  3. Install the NED package (add the argument replace-existing if a previous version has been loaded):

     ```
     admin@ncs# software packages install cisco-iosxr_gnmi-1.0
     admin@ncs# software packages list
     package {
      name ncs-6.0-cisco-iosxr_gnmi-1.0.tar.gz
      installed
     }
     ```

  4. Load the NED package

     ```
     admin@ncs# packages reload
     admin@ncs# software packages list
     package {
       name ncs-6.0-cisco-iosxr_gnmi-gen-1.0
       loaded
     }
     ```


## 1.3 Configure the NED in NSO
-------------------------------

  This section describes the steps for configuring a device instance
  using the newly installed NED package.

  - Start a NSO CLI session:

    ```
    > ncs_cli -C -u admin
    ```

  - Enter configuration mode:

    ```
    admin@ncs# configure
    Entering configuration mode terminal
    admin@ncs(config)#
    ```

  - Configure a new authentication group (my-group) to be used for this device:

    ```
    admin@ncs(config)# devices authgroup group my-group default-map remote-name <user name on device> \
                       remote-password <password on device>
    ```

  - Configure a new device instance (example: dev-1):

    ```
    admin@ncs(config)# devices device dev-1 address <ip address to device>
    admin@ncs(config)# devices device dev-1 port <port on device>
    admin@ncs(config)# devices device dev-1 device-type generic ned-id cisco-iosxr_gnmi-gen-1.0
    admin@ncs(config)# devices device dev-1 state admin-state unlocked
    admin@ncs(config)# devices device dev-1 authgroup my-group
    ```
    **IMPORTANT**:

    The *device-type* shall always be set to *generic* when configuring a device instance
    to use a 3PY NED. A common mistake is configuring it as *netconf*, which will cause
    NSO to use its internal netconf client instead.


  ####   Additional configurations

  ##### TLS

  Set up TLS configurables if needed. The Cisco IOSXR devices typically has at least server certificate authentication enabled by default.

  -  Enable TLS

  ```
  # devices device dev-1 ned-settings cisco-iosxr_gnmi connection tls enable true
  ```

  -  Configure Server TLS authentication


   <u>Alternative 1:</u>
   Accept any SSL certificate presented by the device. This is unsafe and should only be used for testing purposes.

  ```
  # devices device dev-1 ned-settings cisco-iosxr_gnmi connection tls accept-any true
  ```

   <u>Alternative 2:</u>
   Configure a specific trust manager certificate for the device. Specify the path to the certificate file used by the device.

  ```
  # devices device dev-1 ned-settings cisco-iosxr_gnmi connection tls certificate <enter>
  ```

   Enter the multi line content of a PEM formatted CA/server certificate. Including the *-----BEGIN CERTIFICATE-----* banners etc.

   Finish with a **<ctrl>-<d>**

   Use the Unix tool 'openssl' to fetch the PEM certificate from a device:

    In a Unix shell:
     ```
     > openssl s_client -connect <device address>:<port>
     ```

  ##### Optional TLS settings

  -  Configure TLS certificate authority overrides

      ```
      # devices device dev-1 ned-settings cisco-iosxr_gnmi connection tls override-authority [ <host 1> <host 2> ]
      ```
  -  Configure the NED for mutual TLS

  ```
  # devices device dev-1 ned-settings cisco-iosxr_gnmi connection tls mutual-tls client certificate <enter>
  ```

   Enter the multi line content of a PEM formatted client certificate. Including the *-----BEGIN CERTIFICATE-----* banners etc.
   Finish with a <ctrl>-d>

       # devices device dev-1 ned-settings cisco-iosxr_gnmi connection tls mutual-tls client key <enter>
   Enter the multi line content of a PEM formatted private key. Including the -----BEGIN PRIVATE KEY----- banners etc.
   Finish with a <ctrl>-d>

       # devices device dev-1 ned-settings cisco-iosxr_gnmi connection tls mutual-tls client key-password <value>
  -  Configure TLS ciphers to be used for server/client TLS authentication

  ```
   # devices device dev-1 ned-settings cisco-iosxr_gnmi connection tls ciphers [ <cipher 1> <cipher 2>... ]
  ```

  - Finally commit the configuration

    ```
    admin@ncs(config)# commit
    ```

  - Verify configuration, using a sync-from.

    ```
    admin@ncs(config)# devices device dev-1 sync-from
    result true
    ```

  If the sync-from was not successful, check the NED configuration again.


# 2. Optional debug and trace setup
-----------------------------------

  It is often desirable to see details from when and how the NED interacts with the device(Example: troubleshooting)

  This can be achieved by configuring NSO to generate a trace file for the NED. A trace file
  contains information about all interactions with the device. Messages sent and received as well
  as debug printouts, depending on the log level configured.

  NSO creates one separate trace file for each device instance with tracing enabled.
  Stored in the following location:

  `$NSO_RUNDIR/logs/ned-cisco-iosxr_gnmi-gen-1.0-<device name>.trace`

  Do as follows to enable tracing in one specific device instance in NSO:


  1. Start a NSO CLI session:

     ```
     > ncs_cli -C -u admin
     ```

  2. Enter configuration mode:

     ```
     admin@ncs# configure
     Entering configuration mode terminal
     admin@ncs(config)#
     ```

  3. Enable trace raw:

     ```
     admin@ncs(config)# devices device dev-1 trace raw
     admin@ncs(config)# commit
     ```

     Alternatively, tracing can be enabled globally affecting all configured device instances:

     ```
     admin@ncs(config)# devices global-settings trace raw
     admin@ncs(config)# commit
     ```

  4. Configure the log level for printouts to the trace file:

     ```
     admin@ncs(config)# devices device dev-1 ned-settings cisco-iosxr_gnmi logger \
                       level [debug | verbose | info | error]
     admin@ncs(config)# commit
     ```

     Alternatively the log level can be set globally affecting all configured
     device instances using this NED package.

     ```
     admin@ncs(config)# devices global-settings ned-settings cisco-iosxr_gnmi logger \
                       level [debug | verbose | info | error]
     admin@ncs(config)# commit
     ```

  The log level 'info' is used by default and the 'debug' level is the most verbose.

  **IMPORTANT**:
  Tracing shall be used with caution. This feature does increase the number of IPC messages sent
  between the NED and NSO. In some cases this can affect the performance in NSO. Hence, tracing should
  normally be disabled in production systems.


  An alternative method for generating printouts from the NED is to enable the Java logging mechanism.
  This makes the NED print log messages to common NSO Java log file.

  `$NSO_RUNDIR/logs/ncs-java-vm.log`

  Do as follows to enable Java logging in the NED

  1. Start a NSO CLI session:

     ```
     > ncs_cli -C -u admin
     ```

  2. Enter configuration mode:

     ```
     admin@ncs# configure
     Entering configuration mode terminal
     admin@ncs(config)#
     ```

  3. Enable Java logging with level all from the NED package:

     ```
     admin@ncs(config)# java-vm java-logging logger com.tailf.packages.ned.iosxr \
                       level level-all
     admin@ncs(config)# commit
     ```

  4. Configure the NED to log to the Java logger

     ```
     admin@ncs(config)# devices device dev-1 ned-settings cisco-iosxr_gnmi logger java true
     admin@ncs(config)# commit
     ```

     Alternatively Java logging can be enabled globally affecting all configured
     device instances using this NED package.

     ```
     admin@ncs(config)# devices global-settings ned-settings cisco-iosxr_gnmi logger java true
     admin@ncs(config)# commit
     ```

  **IMPORTANT**:
  Java logging does not use any IPC messages sent to NSO. Consequently, NSO performance is not
  affected. However, all log printouts from all log enabled devices are saved in one single file.
  This means that the usability is limited. Typically single device use cases etc.

# 3. Dependencies
-----------------

  This NED has the following host environment dependencies:

  - Java 1.8 (NSO version < 6.2)
  - Java 17 (NSO version >= 6.2)
  - Gnu Sed

  Dependencies for NED recompile:

   - Apache Ant
   - Bash
   - Gnu Sort
   - Gnu awk
   - Grep
   - Python3 (with packages: re, sys, getopt, subprocess, argparse, os, glob)


# 4. Sample device configuration
--------------------------------

  The example below has been successfully verified using a Cisco IOSXR VM running version v24.3.1.
  ```
  devices authgroups group dev-1
    default-map remote-name <user name>
    default-map remote-password <password>
  !
  devices device dev-1
    address         <address to device>
    port            <port used by gNMI service on device>
    authgroup       dev-1
    device-type generic ned-id cisco-iosxr_gnmi-gen-1.1
    ned-settings cisco-iosxr_gnmi connection tls enable false
  !
  ```


# 5. Built in RPC actions
---------------------------------

  ## 5.1. rpc clean-package
  -------------------------

    Cleans the NED package from all downloaded third party YANG files.

      Input arguments:

      - verbose <empty>

        Print the full clean output also for successful executions (otherwise only printed on errors).


  ## 5.2. rpc export-package
  --------------------------

    Export the customized and rebuilt NED. The exported archive file can then be used to install the
    NED package in other NSO instances. The name of the file will have the following format ncs-<NSO
    version>-<NED name>-<NED-version>-customized.tgz.

      Input arguments:

      - destination <string> (default /tmp)

        Set destination directory for the exported archive file.


      - suffix <string> (default -customized)

        Configure a customized suffix to the name of the archive file.


  ## 5.3. rpc get-modules
  -----------------------

    Fetch the YANG modules advertised by the device, from device or given source.

      Input arguments:

      - module-include-regex <string>

        Regular expression matching all YANG models to be included in the download. Example:
        openconfig-.*.


      - module-exclude-regex <string>

        Regular expression matching all YANG models to be excluded from the download. Example:
        tailf-.*.


      - namespace-include-regex <string>

        Regular expression matching all namespaces to be included in the download. Example: tailf-.*.


      - namespace-exclude-regex <string>

        Regular expression matching all namespaces to be excluded from the download. Example:
        tailf-.*.


      - module-additional-include-regex <string>

        Regular expression matching additional YANG models that are not advertised by the device. For
        instance vendor specific deviation models. Example: cisco-nx-openconfig-deviations.*.


      - module-additional-exclude-regex <string>

        Regular expression matching exceptions from the additional-include-regex.


      - profile <union>

        Use a download profile to match a predefined subset of matching YANG files.


      - local-dir <string>

        Path to the directory where the YANG files are to be copied (defaults to src/yang in package).


      - ignore-errors <empty>

        Ignore errors during download. For example missing files of failed revision checks.


        Either of:

          - remote device <empty>

            The device itself.

        OR:

          - remote dir <string>

            A directory on the local host holding all YANG files. For instance a local clone of a git
            repository.

        OR:

          - remote archive <string>

            A path to a zip/tgz archive file containing the YANG files.

        OR:

          - remote git repository <string>

            The URL to the git repository. Example: https://github.com/YangModels/yang.git.

          - remote git dir <string>

            Path to a sub directory inside the git repo where the YANG files can be found. Example:
            vendor/cisco/nx/10.1-2.

          - remote git checkout <string>

            Optionally, a name of a branch/tag in the git repo where the YANG files can be found.
            Example: master.

          - remote git include-dir <string>

            Optional extra include paths to be used when searching for YANG files. Each include path
            is relative to the git root directory.

          - remote git authentication method <enum> (default none)

            Configure authentication method to use when the NED interacts with the RESTCONF device.

            pat   - Personal Access Token.

            none  - No additional authentication is done.

          - remote git authentication pat username <string> (default git)

            The username to use for authentication.

          - remote git authentication pat access-token <string>

            The access token to use for authentication.


  ## 5.4. rpc list-modules
  ------------------------

    List the YANG modules advertised by the device. Including revision tag.

      Input arguments:

      - module-include-regex <string>

        Regular expression matching all YANG models to be included in the download. Example:
        openconfig-.*.


      - module-exclude-regex <string>

        Regular expression matching all YANG models to be excluded from the download. Example:
        tailf-.*.


      - namespace-include-regex <string>

        Regular expression matching all namespaces to be included in the download. Example: tailf-.*.


      - namespace-exclude-regex <string>

        Regular expression matching all namespaces to be excluded from the download. Example:
        tailf-.*.


      - module-additional-include-regex <string>

        Regular expression matching additional YANG models that are not advertised by the device. For
        instance vendor specific deviation models. Example: cisco-nx-openconfig-deviations.*.


      - module-additional-exclude-regex <string>

        Regular expression matching exceptions from the additional-include-regex.


      - profile <union>

        Use a download profile to match a predefined subset of matching YANG files.


  ## 5.5. rpc list-profiles
  -------------------------

    Fetch a list of all predefined download profiles supported by the NED.

      No input arguments


  ## 5.6. rpc rebuild-package
  ---------------------------

    Rebuild the NED package directly from within NSO. This invokes the gnu make internally.

      Input arguments:

      - verbose <empty>

        Print the full build output also for successful builds (otherwise only printed on errors).


        Either of:

          - use-presets from-cache <empty>

            Use settings cached from the previous build.

        OR:

          - use-presets from-file <string>

            Use settings from the specified file path.


      - build-namespace-classes <empty>

        Generate Python and Java namespace classes for each YANG file.


      - compilation-workers <union>

        Enable parallel compilation of third-party YANG files to improve performance. Note: This
        option requires NSO 6.8 or later and has no effect on earlier versions.


      - use-module-as-prefix <empty>

        Instructs the NSO YANG compiler to use the YANG module name as the prefix instead of the
        prefix declared in the YANG file. By default, the declared prefix is used. Enabling this
        option changes how schema nodes are referenced in NSO, including through the Maagic and Maapi
        APIs. Use this option with caution, as it may cause unexpected side effects. The primary use
        case is migrating from an older NED schema that used module names as prefixes. Note that the
        NED setting transaction/accept-module-as-prefix must also be enabled in the rebuilt NED to
        make it function properly.


      - profile <string>

        Apply a certain build profile.


      - filter scope dir <string>

        Directory containing one or many xml file representing the wanted scope.


      - filter trim-schema method <enum> (default patch)

        Select method to be used for trimming.

        deviate  - Trim by creating a YANG deviation file containing all selected nodes.

        patch    - Trim by patching the YANG models and remove all selected nodes from them before
                   they are being compiled.


        Either of:

          - filter trim-schema nodes <string>

            List of nodes to trim. Use one of the pre-defined top node names. Alternatively, specify a
            custom xpath to trim (prefix is mandatory on each element in the path).

        OR:

          - filter trim-schema all-unused <empty>

            Trim all currently unused nodes in the schema. This means all config nodes that are
            currently not populated in CDB.

        OR:

          - filter trim-schema all-with-status <enum>

            Trim all nodes in the schema annotated with matching 'status' statements.

            deprecated  - Means node is still supported, but usage no longer recommended.

            obsolete    - Means node is not supported anymore, and should not be used.

        OR:

          - filter trim-schema nodes-from-file <string> (default /tmp/nedcom-trim-schema-nodes.txt)

            Specify a path to a custom file to be used for trimming nodes. The file shall contain
            schema paths, including relevant prefixes to all nodes to be trimmed. One schema path per
            line.

        OR:

          - filter trim-schema custom-deviation-file <string>

            Specify a path to a custom YANG deviation file to be used for trimming the schema. The
            file shall comply to the standard for deviation files and contain paths to all nodes to be
            trimmed from the schema.

        OR:


      - filter auto-config dir <string>

        Directory containing the files used for auto-config filtering. The following files must be
        present: before.xml and after.xml.


      - filter auto-config file <string> (default /tmp/nedcom-auto-deviations.yang)

        Name of auto generated deviation file.


      - ned-id major <string>

        Set a custom major number in the generated ned-id.


      - ned-id minor <string>

        Set a custom minor number in the generated ned-id.


      - ned-id suffix <string>

        Set a custom suffix in the generated ned-id.


      - local-dir <string>

        Path to the directory where the YANG files are to be copied (defaults to src/yang in package).


      - additional-build-args <string>

        Additional arguments to pass to build(make) commands.


  ## 5.7. rpc show-default-local-dir
  ----------------------------------

    Show the path to the default directory where the YANG files are to be copied. I.e <path to current
    NED package>/src/yang.

      No input arguments


  ## 5.8. rpc show-loaded-schema
  ------------------------------

    Display the schema currently built into the NED package. Each node will by default be listed with
    a schema path.

      Input arguments:

      - scope <enum> (default all)

        Select the scope for the nodes that will be listed.

        all     - Display all nodes in the schema. This is the default.

        used    - Display only the config nodes in use, i.e currently populated in CDB.

        unused  - Display only the config nodes that are not in use.

        rpcs    - Display the rpc nodes defined in the schema.


      - with-status <enum>

        Only select nodes annotated with matching 'status' statements.

        deprecated  - Means node is still supported, but usage no longer recommended.

        obsolete    - Means node is not supported anymore, and should not be used.


      - count <empty>

        Count the nodes and return the sum instead of the full list of nodes.


      - details <empty>

        Display schema details like must/when expression, leafrefs and leafref targets.


      - root-paths <string>

        Specify root paths for which nodes shall be listed or counted. Only nodes with a schema path
        starting any of the specified roots will then be processed.


      - config <true|false> (default true)

        Set to false to display non config nodes in the schema. Note: scope will in this case be
        'all'.


      - output file <string>


      - developer generate-schypp-pragmas pragma <enum> (default remove)

        Set pragma type.

        remove   - remove.

        replace  - replace.


      - developer generate-schypp-pragmas statement <enum>

        Set the yang statement for the pragma.

        must    - must.

        when    - when.

        unique  - unique.

        type    - type.


      - developer generate-schypp-pragmas pattern <string>

        Configure the pattern to search for matching statements. Use ".*" to match any string.


      - developer generate-schypp-pragmas replace-with <string>

        For replace pragmas, set replacement for statements matching the pattern.


      - developer generate-schypp-pragmas add-comment <empty>

        Prepend extra comment containing info about the statement.


  ## 5.9. rpc xpath-trace-analyzer
  --------------------------------

    A tool for analyzing NSO XPath traces, designed to identify inefficient or problematic XPath
    expressions in third-party YANG files that may negatively impact NSO performance.

      Input arguments:

      - file <string> (default logs/xpath.trace)

        Path to the NSO xpath trace file to use. The xpath trace file used by the current NSO will be
        used by default.


      - number-of-entries <uint8> (default 10)

        Set the number of entries to display in the generated top list.

  ## 5.7. live-status exec any
   ----------------------------------

  ### exec any get
  The NED supports a generic versatile get action which can be used for doing any type of read operation towards a Cisco IOSXR gNMI device.

  ```
  exec any get origin <origin> encoding <encoding> path <path>
  ```

  ##### Mandatory arguments

  ```
  path <string> - Specify the path to be used for the gNMI GET operation.
  								This can also be a IOSXR CLI command in case the optional origin argument is set to 'cli'
  ```

  ##### Optional arguments

  ```
  origin <string> - Specify the gNMI origin to be used for the GET operation.

  Cisco IOSXR supports the following predefined origins:
   - cisco_cli    : Used for tunneling CLI commands through gNMI
   - cisco_native : Used for accessing the IOSXR native data models
   - openconfig   : Used for accessing the openconfig datamodels

  An empty origin is regarded as 'openconfig' by IOSXR.

  encoding <string> - Specify the gNMI encoding to be used. The following predefined encodings are supported by IOSXR: JSON_IETF, JSON, ASCII
  ```

  ##### Example

  ```
  admin@ncs# devices device dev-1 live-status exec any get encoding JSON_IETF path /openconfig-interfaces:interfaces/interface
  response {
      "interfaces":{
          "interface":[{
              "name":"GigabitEthernet0/0/0/0",
              "openconfig-if-tunnel:tunnel":{
                  "ipv6":{
                      "router-advertisement":{
                          "state":{
                              "other-config":false,
                              "managed":false,
                              "mode":"ALL",
                              "enable":true
                          },
                          "config":{
                              "other-config":false,
                              "managed":false,
                              "mode":"ALL",
                              "enable":true
                          }
                      }
                  }
              },
  ...
  ...
  ```


  ## 5.8. live-status exec gnoi
   ----------------------------------

  The *gRPC* Network Operations Interface (*gNOI*) defines a set of *gRPC*-based services for executing operational commands on network devices. The *gNOI* command interface is supported on IOSXR 7.11.1 and later. Currently limited to the categories *system* and *file*.
  This NED supports a number of *gNOI* commands that can be executed on a IOSXR target.

  ### exec gnoi system
  This container contains all system *gNOI* commands.

  #### time
  Check time on the device

  ```
  exec gnoi system time
  ```

  #### ping
  Execute ping on device

  ```
  exec gnoi system ping <arguments>
  ```
  ##### Mandatory arguments

  ```
  - destination <string> - Destination address.
  ```
  ##### Optional arguments

  ```
  - source <string> - Source address.

  - count <uint8> (default 1) - Number of packets.

  - l3protocol <IPV4|IPV6> (default IPV4) - Layer3 protocol requested for the ping.

  - interval <uint64> - Nanoseconds between requests.

  - size <uint32> - Size of request packet. (excluding ICMP header)

  - doNotFragment <boolean> - Set the do not fragment bit. (IPv4 destinations)

  - doNotResolve <boolean> - Layer3 protocol requested for the ping.
  ```

  #### traceroute
  Execute traceroute on device.

  ```
  exec gnoi system traceroute <arguments>
  ```
  ##### Mandatory arguments

  ```
  - destination <string> - Destination address.
  ```
  ##### Optional arguments

  ```
  - source <string> - Source address.

  - initialTtl <uint8> (default 1) - Initial TTL.

  - maxTtl <unit8> (default 30) - Maximum number of hops.

  - l3protocol <IPV4|IPV6> (default IPV4) - Layer-3 protocol requested.

  - l4protocol <ICMP|TCP|UDP> (default ICMP) - Layer-4 protocol requested

  - doNotFragment <boolean> - Set the do not fragment bit. (IPv4 destinations)

  - doNotResolve <boolean> - Layer3 protocol requested for the ping.
  ```
  #### killProcess
  Kill a process on the device. Either pid or process name must be specified

  ```
  exec gnoi system killProcess <arguments>
  ```

  ##### Mandatory arguments

  ```
  - pid <uint32> - The pid of the process to be killed.
  - name <string> - The name of the process to be killed.
  ```

  ##### Optional arguments

  ```
  - signal <SIGNAL_TERM|SIGNAL_KILL|SIGNAL_HUP> - Termination signal to be sent to the process
  - restart <boolean>
  ```

  #### reboot
  Reboot the device

  ```
  exec gnoi system reboot <arguments>
  ```
  ##### Optional arguments

  ```
  - delay <uint64> - Delay in nanoseconds before issuing reboot.

  - message <string> - Informational reason for the reboot.

  - force <boolean> - Force reboot if sanity checks fail. (ex. uncommited configuration)

  - method <COLD|POWERDOWN|HALT|WARM|NSF|POWERUP> (default COLD) - Reboot method
  ```
  #### cancelReboot
  Cancel reboot of the device.

  ```
  exec gnoi system cancelReboot <arguments>
  ```
  ##### Optional arguments

  ```
  - message <string> - Informational reason for the cancel
  ```
  #### rebootStatus
  Check reboot status on the device.

  ```
  exec gnoi system rebootStatus
  ```
  #### switchControlProcessor
  Switch from the current route processor to the provided route processor.

  ```
  exec gnoi system switchControlProcessor
  ```


# 6. Built in live-status show
------------------------------

  The Cisco IOSXR gNMI NED has full support for fetching operational data via the NSO live-status API.


# 7. Limitations
----------------

  This NED provides a gNMI client which is gNMI protocol level compliant with Cisco IOS XR for actions like reading data, deploying config and rpc:s.

  The gNMI agent running on IOS XR is still very much under continuous development. This includes the behaviour on gNMI protocol level. Hence, some additional adaptions of the NED might be necessary when used with older versions of IOS XR. This can usually be done through the NED settings available for customization or the protocol behaviour.

  The NED has been tested using a set of config samples based on customer use cases.

  Issues related to deploying config are usually caused by new currently unknown behaviour in the IOS XR gNMI agent for certain config nodes. If this happens further adaptions of the NED are usually necessary.  <u>It is encouraged to contact the Cisco NED team for help in any such matter.</u> Create a support case with a description of the issue and the use case. 

  Cisco IOS XR up to version 7.11.1 has the following limitations directly affecting the NED operation:

  - gNOI file download is supported but broken. Can not be used for YANG model download
  - gNMI telemetry of type STREAM/SAMPLE is sent out in a scattered way. The device is however not able to signal when all fragments for a sample have been transmitted. So NED telemetry gathering feature can not be used.


# 8. How to report NED issues and feature requests
--------------------------------------------------

  **Issues like bugs and errors shall always be reported to the Cisco NSO NED team through
  the Cisco Support channel:**

  - <https://www.cisco.com/c/en/us/support/index.html>
  - <https://developer.cisco.com/docs/nso/#!support/network-service-orchestrator-support>

  The following information is required for the Cisco NSO NED team to be able
  to investigate an issue:

    - A detailed recipe with steps to reproduce the issue.
    - A raw trace file generated when the issue is reproduced.
    - Access to a device where the issue can be reproduced by the Cisco NSO NED team.
      This typically means both read and write permissions are required.
      Pseudo access via tools like Webex, Zoom etc is not acceptable.
      However, it is ok with device access through VPNs, jump servers etc though.

  Do as follows to gather the necessary information needed for your device, here named 'dev-1':

  1. Enable full debug logging in the NED

     ```
     ncs_cli -C -u admin
     admin@ncs# configure
     admin@ncs(config)# devices device dev-1 ned-settings cisco-iosxr_gnmi logging level debug
     admin@ncs(config)# commit
     ```

  2. Configure the NSO to generate a raw trace file from the NED

     ```
     admin@ncs(config)# devices device dev-1 trace raw
     admin@ncs(config)# commit
     ```

  3. If the NED already had trace enabled, clear it in order to submit only relevant information

     Do as follows for NSO 6.4 or newer:

     ```
     admin@ncs(config)# devices device dev-1 clear-trace
     ```

     Do as follows for older NSO versions:

     ```
     admin@ncs(config)# devices clear-trace
     ```

  4. Run a compare-config to populate the trace with initial device config

     ```
     admin@ncs(config)# devices device dev-1 compare-config
     ```

  5. Reproduce the found issue using ncs_cli or your NSO service.
     Write down each necessary step in a reproduction report.

  6. Gather the reproduction report and a copy of the raw trace file
     containing data recorded when the issue happened.

  7. Contact the Cisco support and request to open a case. Provide the gathered files
     together with access details for a device that can be used by the
     Cisco NSO NED when investigating the issue.


  **Requests for new features and extensions of the NED are handled by the Cisco NSO NED team when
  applicable. Such requests shall also go through the Cisco support channel.**

  The following information is required for feature requests and extensions:

  1. A detailed use case description, with details like:
     - Data of interest
     - The kind of operations to be used on the data. Like: 'read', 'create', 'update', 'delete'
       and the order of the operation
     - Device APIs involved in the operations (For example: REST URLs and payloads)
     - Device documentation describing the operations involved

  2. Run sync-from # devices device dev-1 sync-from (if relevant)

  3. Attach the raw trace to the ticket (if relevant)

  4. Access to a device that can be used by the Cisco NSO NED team for testing and verification
     of the new feature. This usually means that both read and write permissions are required.
     Pseudo access via tools like Webex, Zoom etc is not acceptable. However, it is ok with access
     through VPNs, jump servers etc.


# 9. How to rebuild a NED
--------------------------

  Check the README-rebuild.md file, chapter 1.3, for more information.


# 10. Using the NED for Telemetry

## Introduction

This NED supports subscribing to telemetry events using the telemetry feature introduced in NSO 6.7. With this capability, NSO can act as a telemetry subscriber towards managed devices, enabling powerful automation patterns at the service layer — such as feedback loops that provision configuration on a device and then automatically react when that configuration becomes active.

### Prerequisites

- The NED is used together with **NSO 6.7** or newer.
- The managed device supports **gNMI Telemetry**. This is true for all recent versions of IOS XR.

### Restrictions

The NSO telemetry feature is designed to assist with provisioning — for example, by receiving automatic notifications when a provisioned configuration becomes active. It is generally not intended for high-frequency telemetry data reception.

The Cisco IOS XR platform also has some telemetry-related limitations:
- Subscriptions can only be made for events related to operational data. Changes to configuration do not currently trigger telemetry events. This restriction applies to all IOS XR versions up to at least 25.4.1.
- The `on-change` subscription type is supported only for certain parts of the IOS XR YANG schemas. The `periodic` subscription type is supported across the entire IOS XR schema.

For full details, refer to the IOS XR documentation.

### Background: gNMI Telemetry

**gNMI (gRPC Network Management Interface)** is a network management protocol developed by the [OpenConfig](https://www.openconfig.net/) working group. It uses [gRPC](https://grpc.io/) as the transport layer and Protocol Buffers for message encoding, providing a high-performance, modern alternative to traditional management interfaces like NETCONF and SNMP.

A central feature of gNMI is its **Subscribe RPC**, which allows a client to establish long-lived telemetry subscriptions towards a device. Instead of repeatedly polling the device for state, the client opens a subscription stream and the device pushes updates as they occur or at defined intervals.

gNMI supports three subscription modes:

| Mode                  | Behavior                                                     |
| :-------------------- | :----------------------------------------------------------- |
| **ON_CHANGE**         | The device sends an update only when the value of a subscribed path changes. Ideal for configuration state, protocol status, and other data where changes are discrete events. Not all paths on a device may support this mode. |
| **SAMPLE** (Periodic) | The device sends a snapshot of the subscribed data at a fixed interval. Suitable for counters, statistics, and any data that changes frequently and continuously. |
| **TARGET_DEFINED**    | The device chooses the most appropriate mode (on-change or periodic) for each path based on its own internal classification. This mode offers flexibility but means the behavior may vary across paths and device platforms. Currently not supported by the NSO telemetry feature. |

Key characteristics of gNMI telemetry include:

- **Path-based subscriptions** — Subscriptions target specific paths in the device's YANG schema, giving precise control over what data is streamed.
- **Efficient transport** — gRPC provides HTTP/2-based streaming with low overhead, making it well suited for high-frequency telemetry data.
- **Structured encoding** — Updates are encoded using Protocol Buffers or JSON, ensuring a compact and well-defined message format.
- **Initial synchronization** — When a subscription is established, the device can send a full snapshot of the current state before switching to incremental updates, ensuring the subscriber starts with a known baseline.
- **Heartbeat intervals** — A heartbeat can be configured to let the device send periodic keep-alive messages even when no data has changed, allowing the subscriber to detect a silent connection failure.
- **Redundancy suppression** — The device can be instructed to suppress updates that carry the same value as the previously sent update, reducing unnecessary traffic.

By leveraging gNMI telemetry through this NED, NSO gains a real-time, event-driven view of device state — a foundation for building closed-loop automation and reactive service logic.

## How It Works

NSO does not have native support for parsing gNMI messages. Instead, this NED transforms received gNMI telemetry messages into a corresponding YANG-Push format that NSO can parse and process. This translation is transparent to the service layer — services interact with the telemetry data using the same NSO APIs regardless of whether the underlying protocol is gNMI or YANG-Push.

------

## Configuring a Telemetry Subscription

Telemetry subscriptions are configured under each device's `telemetry` container:

```none
/devices/device/<name>/telemetry/subscription/<name>
```

You can set up one or more subscriptions per device. Each subscription must specify, at a minimum, a **subscription mode** (`periodic` or `on-change`) and a set of **paths** (in XPath format) pointing to the locations of interest in the device schema.

### General Subscription Settings

The telemetry subscription model in NSO is designed around YANG-Push concepts. When using a gNMI NED, some of these settings are not applicable since gNMI uses its own subscription semantics. The table below indicates which settings are used and which are not relevant for gNMI-based subscriptions.

| Setting                      | Description                                                  |
| :--------------------------- | :----------------------------------------------------------- |
| `name`                       | Subscription name (used as the list key).                    |
| `local-user`                 | The NSO user whose authentication credentials are used when connecting to the device for the telemetry session. |
| `datastore`                  | Not used for gNMI NEDs.                                      |
| `xpaths`                     | XPath filter pointing to the paths of interest in the device schema. |
| `subtree`                    | Not used for gNMI NEDs.                                      |
| `periodic`                   | Enables **periodic** (SAMPLE) mode. The device sends a full snapshot of data under the subscribed path at regular intervals. |
| `periodic/period`            | Update interval in centiseconds. Mandatory when using periodic mode. |
| `periodic/anchor-time`       | Not used for gNMI NEDs.                                      |
| `on-change`                  | Enables **on-change** (ON_CHANGE) mode. The device sends an update only when a node under the subscribed path has changed. Note that on-change may only be supported for certain parts of the device schema. |
| `on-change/dampening-period` | Not used for gNMI NEDs.                                      |
| `on-change/sync-on-start`    | Not used for gNMI NEDs.                                      |
| `on-change/excluded-change`  | Not used for gNMI NEDs.                                      |
| `reconnect-interval`         | How often (in seconds) to retry a failed subscription. Default: `60`. |
| `setting`                    | A list of key/value pairs for NED-specific settings (see below). |

### NED-Specific Settings

The following settings are configured in the `setting` list. Because this list accepts arbitrary key/value string pairs, it is important that both keys and values are spelled **exactly** as shown below.

| Key                            | Description                                                  |
| :----------------------------- | :----------------------------------------------------------- |
| `allow-aggregation`            | When set to `true`, the NED signals to the device that it is allowed to aggregate multiple subscription updates into a single gNMI message. This can improve efficiency when many paths are changing simultaneously but may increase message latency. Default: `false`. |
| `config-only`                  | When set to `true`, the telemetry subscription delivers configuration updates only. This option requires the device to support the gNMI extension `ConfigSubscription`. Default: `false`. |
| `force-raw`                    | When set to `true`, `yang-push`, or `gnmi`, the NED delivers telemetry events to NSO as raw, unparsed messages instead of model-driven data. By default, telemetry events are parsed by NSO and populated into a synthetic transaction, which allows services to perform standard operations such as diff iteration using the `Maagic` API. In some cases it may be preferable to receive the raw data and handle parsing in the service itself. When raw mode is active, the data is made available at: `/devices/device/<name>/telemetry/subscription/<name>/raw-telemetry`.  <br />Valid values: <br />`true` or `yang-push` — the events are first transformed to YANG-Push format by the NED before they are passed to NSO as raw data. <br />`gnmi` — the events are passed as raw JSON-serialized gNMI messages to NSO.<br />Disabled by default. |
| `gather-updates`               | Some gNMI devices send `periodic` telemetry events as an array of smaller messages, each typically containing an snapshot of a single node. These arrays can contain a large number of messages. <br />When set to `true`, the NED gathers and consolidates such array-based gNMI update messages before forwarding the event to NSO. This can help reduce the number of synthetic transactions created in NSO. Default: `false`. |
| `heartbeat-interval`           | Heartbeat interval in centiseconds. When set, the device is requested to send periodic heartbeat messages even when no data has changed. This allows the NED to detect a silent connection failure and trigger a reconnection. Disabled by default. |
| `rate-limit-drop-log-interval` | Controls how often dropped telemetry events are logged when rate limiting is active. Default: `50`. |
| `rate-limit-period`            | Rate-limit period in centiseconds. When set, the NED ensures that telemetry messages are not forwarded to NSO more frequently than this interval. This is intended as a safeguard against excessively high-frequency updates (e.g., from a misbehaving device). Disabled by default. |
| `suppress-redundant`           | When set to `true`, the NED instructs the device to suppress updates that carry the same value as the previously sent update. This reduces unnecessary traffic for paths whose values remain stable over time. Default: `false`. |
| `updates-only`                 | When set to `true`, the device is instructed to skip the initial synchronization snapshot and only send subsequent updates. This is useful when the subscriber does not need the full current state at subscription startup. Default: `false`. |

------

## Examples

The following examples show how to configure telemetry subscriptions through the NSO CLI.

### Example 1: On-Change Subscription with Rate Limiting

This subscription monitors the interfaces subtree and applies a rate limiter to prevent excessive updates.

```shell
ncs(config)# devices device dev0 telemetry subscription intf-changes \
    local-user admin \
    xpath /oc-if:interfaces \
    on-change \
    setting rate-limit-period value 20
ncs(config-subscription-intf-changes)# commit
```

### Example 2: Periodic Subscription with Raw Delivery

This subscription polls the interfaces subtree every 10 seconds (1000 centiseconds) and delivers the data as raw gNMI messages.

```shell
ncs(config)# devices device dev0 telemetry subscription intf-poll \
    local-user admin \
    xpath /oc-if:interfaces \
    periodic period 1000 \
    setting force-raw value gnmi
ncs(config-subscription-intf-poll)# commit
```

------

## Using Telemetry in Service Applications

This section provides an overview of how telemetry can be integrated into service applications to assist with provisioning and monitoring. For full details, refer to the NSO documentation.

### Toolkit Components

The service developer's toolkit for working with telemetry consists of two main components:

1. **Synthetic Telemetry Transactions**
   - For **model-driven** telemetry events, NSO fully populates the received data into a synthetic transaction. This means you can use standard NSO API operations — such as diff iteration and the Python `Maagic` API — to inspect and react to the data.
   - For **raw** telemetry events, the unparsed data can be read from the synthetic transaction at: `/devices/device/<name>/telemetry/subscription/<name>/raw-telemetry`
2. **Telemetry Kickers**
   - The `telemetry-kicker` (configured under `/kickers`) lets you trigger an action whenever a telemetry event is received that matches a selector expression. This is the primary mechanism for wiring telemetry events into your service logic.

Together, these components enable patterns such as:

- **Feedback-loop provisioning** — Push configuration to a device, then automatically detect when it has taken effect.
- **Alarm propagation** — React to operational state changes on the device and propagate them northbound.

### Example: Feedback-Loop Based BGP Provisioning

The following example demonstrates a simple service application that provisions a BGP neighbor on a device and uses telemetry to detect when that neighbor reaches the `ESTABLISHED` state. When the telemetry event is received, the service automatically updates an operational leaf, which in turn can notify northbound systems (for instance, via a northbound YANG-Push subscription from NSO).

#### Service YANG Model

```yang
module closed-loop-demo {
  yang-version 1.1;
  namespace "http://example.com/closed-loop-demo";
  prefix cld;

  import tailf-common {
    prefix tailf;
  }
  import tailf-ncs {
    prefix ncs;
  }
  import tailf-ncs-kicker-extension {
    prefix kicker;
  }
  revision 2026-02-01 {
    description
      "Initial revision.";
  }

  list autonomous-bgp-router {
    key "device local-as-number";
    uses ncs:service-data;
    ncs:servicepoint closed-loop-demo-servicepoint;
    leaf device {
      type leafref {
        path "/ncs:devices/ncs:device/ncs:name";
      }
    }
    leaf local-as-number {
      type uint32;
    }
    leaf peer-as-number {
      type uint32;
      mandatory true;
    }
    leaf peer-ip-address {
      type string;
      mandatory true;
    }
    leaf operational-state {
      type enumeration {
        enum UNKNOWN;
        enum ESTABLISHED;
        enum TIMEOUT;
      }
      default UNKNOWN;
      config false;
      tailf:cdb-oper {
        tailf:persistent true;
      }
    }
    tailf:action handle-autonomous-bgp-notification {
      tailf:actionpoint handle-autonomous-bgp-notification;
      input {
        uses kicker:telemetry-action-input-params;
      }
      output {
      }
    }
  }
}
```

#### Service Python Module

```python
# -*- mode: python; python-indent: 4 -*-
import ncs
import json
from ncs.application import Service
from ncs.cdb import OperSubscriber
from ncs.dp import Action
from ncs.maapi import Maapi
_ncs = __import__('_ncs') # pylint: disable=invalid-name

class ClosedLoopDemo(Service):
    # The create() callback is invoked inside NCS FASTMAP and
    # must always exist.
    @Service.create
    def cb_create(self, tctx, root, service, proplist):
        self.log.info('Service start autonomous BGB on device {0}, local-as-number: {1}, peer-as-number: {2}, peer-ip-address {3}'.
                      format(service.device, service.local_as_number, service.peer_as_number, service.peer_ip_address))
        name = 'autonomous-bgp-monitor-{0}-{1}'.format(service.device, service.local_as_number)
        kicker = root.kicker__kickers.telemetry_kicker.create(name)
        kicker.selector_expr = "$SUBSCRIPTION_NAME = '{0}'".format(name)
        kicker.kick_node = "/autonomous-bgp-router[device='{0}'][local-as-number='{1}']".format(service.device, service.local_as_number)
        kicker.action_name = 'handle-autonomous-bgp-notification'

        # 2. Setup Monitor
        device = root.devices.device[service.device]
        entry = device.telemetry.subscription.create(name)
        entry.datastore = 'operational'

        entry.xpath = "/oc-netinst:network-instances/network-instance[name='DEFAULT']/protocols/protocol[identifier='oc-pol-types:BGP'][name='bgp']/bgp/neighbors/neighbor[neighbor-address='{0}']/state".format(service.peer_ip_address)
        entry.local_user = 'admin'

        if service.telemetry_mode == 'periodic':
            entry.periodic.create()
            entry.periodic.period = 500
        else:
            entry.on_change.create()
            entry.on_change.sync_on_start = False
        if service.delivery_mode == 'raw':
            entry.setting.create('force-raw')
            entry.setting['force-raw'].value = 'true'

        # 3. Apply Template
        template = ncs.template.Template(service)
        template.apply('closed-loop-demo', None)

class DiffIterator(object):
    def __init__(self, log):
        self.count = 0
        self.log = log

    def __call__(self, kp, op, oldv, newv):
        self.log.info('kp={0}, op={1}, oldv={2}, newv={3}'.format(str(kp), str(op), str(oldv), str(newv)))
        self.count += 1
        return ncs.ITER_RECURSE

class HandleBgpNotification(Action):
    def stop_monitoring(self, kp, kicker_id):
        with ncs.maapi.single_write_trans('admin', 'python', db=_ncs.RUNNING) as edit_th:
            self.log.info("Stopping monitor")
            root = ncs.maagic.get_root(edit_th)
            service_node = ncs.maagic.get_node(edit_th, kp)
            del(root.kicker__kickers.telemetry_kicker[kicker_id])
            del(root.devices.device[service_node.device].telemetry.subscription[kicker_id])
            edit_th.apply()
        with ncs.maapi.single_write_trans('admin', 'python', db=_ncs.OPERATIONAL) as oper_th:
            self.log.info("Setting operational state to ESTABLISHED")
            service_node = ncs.maagic.get_node(oper_th, kp)
            service_node.operational_state = "ESTABLISHED"
            oper_th.apply()

    @Action.action
    def cb_action(self, uinfo, name, kp, input, output, trans):
        self.log.info("Kicker triggered by: {0}".format(input.kicker_id))
        with ncs.maapi.Maapi() as m:
            with ncs.maapi.single_read_trans('admin', 'python', db=_ncs.RUNNING) as th:
                service = ncs.maagic.get_node(th, kp)
                if service.delivery_mode == 'raw':
                    # Delivery is raw yang-push messages
                    data = None
                    self.log.info("RECEIVED RAW TELEMETRY PUSH")
                    with m.attach(input.tid) as kicker_th:
                        root = ncs.maagic.get_root(kicker_th)
                        data = root.devices.device[service.device].telemetry.raw_telemetry

                    if data and 'ietf-yang-patch:yang-patch' in data:
                        # This is a raw on-change push message
                        self.log.info('RECEIVED RAW ON-CHANGE YANG-PUSH')
                        if '"session-state":"established"' in data.lower():
                            self.stop_monitoring(kp, input.kicker_id)
                    elif data:
                        self.log.info('RECEIVED RAW PERIODIC YANG-PUSH')
                        if '"session-state":"established"' in data.lower():
                            self.stop_monitoring(kp, input.kicker_id)
                else:
                    self.log.info("RECEIVED %s TELEMETRY PUSH" % str(service.telemetry_mode).upper())
                    # Standard kicker transaction written by yang-push event
                    with m.attach(input.tid) as kicker_th:
                        root = ncs.maagic.get_root(kicker_th)
                        state = root.devices.device[service.device].live_status.oc_netinst__network_instances.network_instance['DEFAULT'].protocols.protocol['oc-pol-types:BGP','bgp'].bgp.neighbors.neighbor['1.2.3.4'].state
                        if not state:
                            return
                        if state.session_state == 'ESTABLISHED':
                            self.stop_monitoring(kp, input.kicker_id)





# ---------------------------------------------
# COMPONENT THREAD THAT WILL BE STARTED BY NCS.
# ---------------------------------------------
class Main(ncs.application.Application):

    #pylint: disable=attribute-defined-outside-init
    def setup(self):
        # The application class sets up logging for us. It is accessible
        # through 'self.log' and is a ncs.log.Log instance.
        self.log.info('Main RUNNING')

        self.register_service('closed-loop-demo-servicepoint', ClosedLoopDemo)
        self.register_action('handle-autonomous-bgp-notification', HandleBgpNotification)

    def teardown(self):
        # When the application is finished (which would happen if NCS went
        # down, packages were reloaded or some error occurred) this teardown
        # method will be called.

        #self.sub.stop()
        self.log.info('Main FINISHED')
```

#### How It Works

1. When the service is created, it configures a **telemetry kicker** and an **on-change telemetry subscription** targeting the BGP group on the device.
2. As the device detects a change in the subscribed BGP group, it pushes an update to NSO via gNMI, which the NED translates into YANG-Push format.
3. The telemetry kicker fires and invokes the `handle-autonomous-bgp-notification` action.
4. The action inspects the synthetic transaction to check whether the BGP neighbor has reached the `ESTABLISHED` state.
5. If so, the action removes the subscription and kicker (cleanup) and sets the service's `operational-state` leaf to `ESTABLISHED`.
6. Northbound systems subscribed to NSO can then be notified of this state change automatically.


# 11. Using the NED feature load-native-config

This NED has support for the load-native-config feature, meaning that you can load config directly from a file formatted in native device format. Since it is a gNMI NED it is required that the file is formatted as a gNMI SetRequest message, as specified here:  https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md#341-the-setrequest-message

A gNMI SetRequest message is using a JSON structure containing three lists with the self explained names *update*, *replace* and *delete*. Each entry in the update and replace lists is a modify and/or create operation, represented by a gNMI path and a payload element. The latter is a JSON formatted string itself (in cleartext) describing the elements to be modified.

Each entry in the delete list is a delete operation represented by a gNMI path.

Optionally each gNMI SetRequest message can contain a *prefix* which is a gNMI path that will be prepended to all operations in the update, replace and delete lists.

Below is an example of a valid JSON structure that can be used for the load-native-commands feature.

```
{
                 "prefix":{
                 },
                 "update":[{
                     "path":{
                         "elem":[{
                             "key":{
                             },
                             "name":"openconfig-interfaces:interfaces"
                         },{
                             "key":{
                                 "name":"GigabitEthernet0/0/0/0"
                             },
                             "name":"interface"
                         },{
                             "key":{
                             },
                             "name":"config"
                         }]
                     },
                     "val":{
                         "jsonIetfVal":{
                             "description":"TEST"
                         }
                     }
                 }],
                 "replace":[{
                     "path":{
                         "elem":[{
                             "key":{
                             },
                             "name":"tailf-aaa:aaa"
                         },{
                             "key":{
                             },
                             "name":"authorization"
                         },{
                             "key":{
                             },
                             "name":"cmdrules"
                         },{
                             "key":{
                                 "index":"1"
                             },
                             "name":"cmdrule"
                         }]
                     },
                     "val":{
                         "jsonIetfVal":{
                             "context":"*",
                             "command":"*",
                             "group":"root-system",
                             "ops":"rx",
                             "action":"reject"
                         }
                     }
                 }],
                 "delete":[{
                     "elem":[{
                         "key":{
                         },
                         "name":"openconfig-interfaces:interfaces"
                     },{
                         "key":{
                             "name":"GigabitEthernet0/0/0/1"
                         },
                         "name":"interface"
                     }]
                 }]
             }

```

The NSO command *commit dry-run outformat native* is an easy way to generate valid JSON snippets that can be used with the load-native-command feauture.

Example:

```
admin@ncs(config-interface-GigabitEthernet0/0/0/1)# commit dry-run
cli {
    local-node {
        data  devices {
                  device xrv9k-782-gnmi-1 {
                      config {
                          oc-if:interfaces {
                              interface GigabitEthernet0/0/0/1 {
                                  config {
             +                        description TEST;
                                  }
                              }
                          }
                      }
                  }
              }
    }
}
admin@ncs(config-interface-GigabitEthernet0/0/0/1)# commit dry-run outformat native
native {
    device {
        name xrv9k-782-gnmi-1
        data {
                 "prefix":{
                 },
                 "update":[],
                 "replace":[{
                     "path":{
                         "elem":[{
                             "key":{
                             },
                             "name":"openconfig-interfaces:interfaces"
                         },{
                             "key":{
                                 "name":"GigabitEthernet0/0/0/1"
                             },
                             "name":"interface"
                         },{
                             "key":{
                             },
                             "name":"config"
                         }]
                     },
                     "val":{
                         "jsonIetfVal":{
                             "description":"TEST"
                         }
                     }
                 }],
                 "delete":[]
             }
    }
}
```
