java role
=========
[![License](https://img.shields.io/badge/license-Apache-green.svg?style=flat)](https://raw.githubusercontent.com/lean-delivery/ansible-role-java/master/LICENSE)
[![Galaxy](https://img.shields.io/badge/galaxy-lean__delivery.java-blue.svg)](https://galaxy.ansible.com/lean_delivery/java)
[![Quality gate](https://sonarcloud.io/api/project_badges/quality_gate?project=lean-delivery_ansible-role-java)](https://sonarcloud.io/summary/new_code?id=lean-delivery_ansible-role-java)
## Summary

This Ansible role has the following features for:

**OpenJDK**

- Install JRE, JDK
- Additional opportunity to install from openjdk-fallback, repositories, s3, web, chocolatey, local source.

**ZULU**

- Install JDK
- Additional opportunity to install from zulu-fallback, s3, web, local source, chocolatey.

**Amazon Corretto**

- Install JDK 
- Install JRE 8 (Amazon Linux 2 only)
- Additional opportunity to install from fallback, web, local source, s3.

**Oracle Java:**

 - Install JRE, JDK, Server-JRE
 - Additional opportunity to install from s3, web, local source.

**DISCLAIMER**: usage of any version of this role implies you have accepted the
[Oracle Binary Code License Agreement for Java SE](http://www.oracle.com/technetwork/java/javase/terms/license/index.html).

**SAPJVM**

- Install JDK
- Additional opportunity to install from sapjvm-fallback, s3, web, local source.

**Adoptium**

- Install JDK, JRE
- Additional opportunity to install from adoptium-fallback, repositories, web, local source, s3, chocolatey.

**SapMachine**

- Install JDK, JRE
- Additional opportunity to install from sapmachine-fallback, web, local source, chocolatey (only latest version), s3.

**Alibaba Dragonwell 8 JDK**

- Install JDK
- Alibaba Dragonwell 8 corresponds to OpenJDK 8 and is compatible with the Java SE Standard
- Linux x86_64 and AArch64 platforms
- Additional opportunity to install from dragonwell8-fallback, web, local source, s3.


Requirements
------------

 - Version of the ansible for installation: 2.10 - 13
- **Supported OpenJDK version**:
   - 8
      - EL 6: repositories, tarball
      - EL 7: repositories, tarball
      - EL 8: repositories, tarball
      - Ubuntu bionic: repositories, tarball
      - Debian stretch: repositories, tarball
      - Windows: tarball
   - 11
      - EL 6: tarball
      - EL 7: repositories, tarball
      - Ubuntu bionic: repositories, tarball
      - Debian stretch: tarball
      - Windows: tarball
   - 17
   - 21
   - 25
 - **Supported zulu version**:
   - 8
   - 11
   - 17
   - 21
   - 25
 - **Supported Amazon Corretto version**:
   - 8
   - 11
   - 17
   - 21
   - 25
 - **Supported oracle java version**:
   - 7
   - 8
   - 11
   - 12
   - 25
 - **Supported sapjvm version**:
   - 7
   - 8
 - **Supported Adoptium version**:
   - 8
   - 11
   - 12
   - 13
- **Supported SapMachine version**:
    - 11
      - EL 7: fallback
      - EL 8: fallback
      - Ubuntu bionic: fallback
      - Debian stretch: fallback
      - Windows: chocolatey (only latest version, don't support java_minor_version variables), fallback
   - 12
      - EL 7: tarball
      - EL 8: tarball
      - Ubuntu bionic: tarball
      - Debian stretch: tarball
      - Windows: tarball
   - 13
      - EL 7: fallback
      - EL 8: fallback
      - Ubuntu bionic: fallback
      - Debian stretch: fallback
      - Windows: chocolatey (only latest version, don't support java_minor_version variables), fallback
 - **Supported Alibaba Dragonwell version**:
   - 8.0.0
   - 8.1.1
 - **Supported OS**:
   - Ubuntu
     - bionic
     - xenial
     - trusty
   - Debian
     - stretch
     - buster
   - Amazon Linux
   - Amazon Linux 2
   - EL (RHEL/CentOS)
     - 6
     - 7
     - 8
   - Windows
     - 10
     - 2016
     - 2019

## Role Variables
  - `java_distribution` Java distribution type, one of:
     - `openjdk` (default)
     - `oracle_java`
     - `sapjvm`
     - `zulu`
     - `adoptium`
     - `sapmachine`
     - `dragonwell8`
     - `corretto`

        **Notice**: this variable is mandatory in case of installing other distribution than 'openjdk'.

  - `java_package` Java package type.

    Available:
      - `jdk` (default)
      - `jre`

  - `transport` Artifact source transport. Use `fallback` (OpenJDK, SAPJVM, Adoptium, SapMachine, ZULU, Alibaba Dragonwell, Amazon Corretto distributions are supported), `repositories`(OpenJDK, Adoptium, Amazon Corretto distributions are supported), `local`, `web` or `s3` according to your requirements.

    Available:
      - `repositories` Installing java from system repositories (yum or apt, Linux only)
      - `web` Fetching artifact from custom web url
      - `chocolatey` Windows specific package manager (Supported OpenJDK: JDK 11, 12 or JRE 8, SapMachine, ZULU, Adoptium)
      - `local` Local artifact stored on ansible master (can be used as cache for other transport)
      - `s3` Download artifact from s3 bucket (Linux clients only, for Windows please use other transports)
      - `fallback` fetching artifacts from official sites (available for distributions: openjdk, sapjvm, zulu, adoptium, sapmachine, dragonwell8, corretto).   
         This is *default* value for `transport` variable

        **Notice** using `s3` transport requires specific packages to be installed on target host:
          - 'botocore'
          - 'boto'
          - 'boto3'
        These packages are not included in given role. You should install them preliminary.

  - `java_tarball_install` - boolean parameter to choose between tarball and package installation. Default is `true` if `transport` is not `repositories`.
  - `java_major_version` - major version of OpenJDK (8,11,17) or oracle-java (6,7,8, 11 etc.) Default is 12.
  - `java_minor_version` - minor version of oracle-java. For version `8.202` minor will be `202` (default). For OpenJDK this variable not needed setup manually.
  - `java_arch` Java package architecture.

    For supported Linux distributions using the `fallback`
    transport, the target architecture is detected automatically
    from Ansible facts.

    An explicit value overrides automatic detection.

    Supported architecture aliases:
      - `x64`, `x86_64`, `amd64` for 64-bit x86
      - `aarch64`, `arm64` for 64-bit ARM
      - `x86`, `x32`, `i386`, `i486`, `i586`, `i686` for 32-bit x86

    Architecture availability depends on the Java distribution,
    version and package type.

    For OpenJDK installations from system repositories,
    this variable applies only to RHEL-based systems.

  - `java_path` Where java package will be installed.
    **Notice** Not use this variable if transport = repositories selected

    default values depend on OS distribution:
      - RedHat: `/usr/java` (`/usr/lib/jvm` from repositories)
      - Debian: `/usr/lib/jvm`
      - Windows: `C:\Program Files\Java`

  - `java_download_path`: Local folder for downloading artifacts

    Linux default: `/tmp`

    Windows default: `TEMP environment variable`

  - `transport_web` URI for http/https artifact  e.g. "http://my-storage.com/jdk-8u172-linux-x64.tar.gz"
  - `transport_web: "https://download.java.net/java/GA/jdk11/9/GPL/openjdk-11.0.2_linux-x64_bin.tar.gz"` (OpenJDK 11 for example)
  - `transport_local` Path for local artifact e.g. "/tmp/jdk-8u172-linux-x64.tar.gz"

  - `transport_s3_bucket` - s3 bucket name

    default: `s3_bucket`
  - `transport_s3_path` - path to patch folder in bucket

    default: `/folder`
  - `transport_s3_aws_access_key` - aws key. Need to be set as parameter or env variables according to https://docs.ansible.com/ansible/latest/modules/aws_s3_module.html

    default: `{{ lookup('env','AWS_ACCESS_KEY') }}`
  - `transport_s3_aws_secret_key` - aws secret key. Need to be set as parameter or env variables according to https://docs.ansible.com/ansible/latest/modules/aws_s3_module.html

    default: `{{ lookup('env','AWS_SECRET_KEY') }}`

#  Configure Adoptium
  - `adoptium_impl` Adoptium Implementation
     - `hotspot` (default)
     - `openj9`

# Configure executable paths

  - `java_setup_path` - to enable binary path setup. If `true` java binaries are added to system paths, profile is updated and alternatives are set. If set to `false` - no system settings updates will be done excepting performed by package scenarios.   
    default: `true`

# Configure alternatives priority

  - `java_alternative_priority` - priority configuration. Usefull if you need low priority setup.
    default: 100

# Configure unlimited policy

  - `java_unlimited_policy_enabled` - to apply unlimited policy

    default: `false`
  - `java_unlimited_policy_transport` Artifact source transport. Use `fallback`, `local`, `web` or `s3` for more predictable result.   
    defaule: `fallback`

    Available:
      - `web` Fetching artifact from custom web url
      - `local` Local artifact stored on ansible master
      - `s3` artifact in s3 bucket
  - `java_unlimited_policy_transport_web` URI for http/https artifact  e.g. "http://my-storage.com/jce_policy-8.zip"
  - `java_unlimited_policy_transport_local` Path for local artifact e.g. "/tmp/jce_policy-8.zip"
  - `java_unlimited_policy_transport_s3_bucket` - s3 bucket name

    default: `s3_bucket`
  - `java_unlimited_policy_transport_s3_path` - path to patch folder in bucket

    default: `/folder`

## Linux architecture support

Automatic architecture detection is supported for the following
Java distributions when using the `fallback` transport:

| Distribution | x86_64 | AArch64 |
| --- | --- | --- |
| Amazon Corretto | Yes | Yes |
| Adoptium | Yes | Yes |
| OpenJDK | Yes | Yes |
| Azul Zulu | Yes | Yes |
| SapMachine | Yes | Yes |
| Alibaba Dragonwell 8 | Yes | Yes |

The role detects the architecture of the target host, not the
Ansible controller.

Unsupported architectures are rejected before artifact download.

Artifact availability depends on the selected Java version
and upstream vendor support.

### Automatic architecture detection

```yaml
- hosts: all
  become: true
  roles:
    - role: lean_delivery.java
      java_distribution: corretto
      java_major_version: 21
      transport: fallback
```

### Explicit architecture override

```yaml
- hosts: all
  become: true
  roles:
    - role: lean_delivery.java
      java_distribution: corretto
      java_major_version: 21
      java_arch: aarch64
      transport: fallback
```

### Multi-architecture testing

The Molecule integration scenario covers Java installation,
vendor identification, Java and compiler versions, JVM and ELF
binary architecture, and installation idempotence.

The following JDK versions have been tested locally on
Ubuntu 24.04 containers:

| Distribution | Java version |
| --- | --- |
| Amazon Corretto | 21 |
| Adoptium | 21 |
| OpenJDK | 27 (GA at the time of testing) |
| Azul Zulu | 21 |
| SapMachine | 21 |
| Alibaba Dragonwell | 8 |

Local ARM64 tests were executed natively on Apple Silicon,
while AMD64 tests were executed using Docker emulation.

The GitHub Actions multi-architecture workflow is configured
to run these integration tests on native ARM64 and AMD64 runners.

Windows, Oracle Java and SAP JVM are outside the scope of
this automatic architecture detection feature.

## Some examples of the installing current role

ansible-galaxy install lean_delivery.java

Example Playbook
----------------
### Installing OpenJDK GA release from openjdk-fallback (default role behaviour):
```yaml
- name: Install openjdk java
  hosts: all

  roles:
    - role: lean_delivery.java
```

### Installing OpenJDK 25, 21, 17, 11, 8 from repositories:
```yaml
- name: Install openjdk java
  hosts: all

  roles:
    - role: lean_delivery.java
      java_major_version: 21
      transport: repositories
```

### Installing OpenJDK 11 from web:
```yaml
- name: Install openjdk java
  hosts: all

  roles:
    - role: lean_delivery.java
      java_major_version: 11
      java_tarball_install: true
      transport: web
      transport_web: https://download.java.net/java/GA/jdk11/9/GPL/openjdk-11.0.2_linux-x64_bin.tar.gz
```

### Installing OpenJDK 11.0.2 on Windows host with win_chocolatey:
```yaml
- name: Install java
  hosts: windows

  roles:
    - role: lean_delivery.java
      java_package: jdk
      transport: chocolatey
      java_major_version: 11
      java_minor_version: 0.2
```

### Installing ZULU 25, 21, 17, 11, 8 from zulu-fallback:
```yaml
- name: Install zulu
  hosts: all

  roles:
    - role: lean_delivery.java
      java_major_version: 25
      java_distribution: zulu
```

### Installing Amazon Corretto JDK 25, 21, 17, 11, 8 from corretto-fallback:

```yaml
- name: Install Amazon Corretto
  hosts: all

  roles:
    - role: lean_delivery.java
      java_major_version: 25
      java_distribution: corretto
```

### Installing Amazon Corretto JDK 11 on Ubuntu 18.04 from web:

```yaml
- name: Install Amazon Corretto
  hosts: all

  roles:
    - role: lean_delivery.java
      java_distribution: corretto
      transport: web
      transport_web: https://d3pxv6yz143wms.cloudfront.net/11.0.5.10.1/amazon-corretto-11.0.5.10.1-linux-x64.tar.gz
```

### Installing Oracle java 8 from local file:
```yaml
- name: Install oracle java
  hosts: all

  roles:
    - role: lean_delivery.java
      java_distribution: oracle_java
      transport: local
      transport_local: /tmp/jdk-8u181-linux-x64.tar.gz
```

### Installing Oracle java 25 from web:
```yaml
- name: Install oracle java
  hosts: all

  roles:
    - role: lean_delivery.java
      java_distribution: oracle_java
      java_major_version: 25
      transport: web
      transport_web: https://download.oracle.com/java/25/latest/jdk-25_linux-x64_bin.tar.gz
```

### Installing Oracle java 8 from S3 bucket:
Before install you should prepare host to use aws_s3 module
https://docs.ansible.com/ansible/latest/modules/aws_s3_module.html#requirements

```yaml
- name: Install java
  hosts: all
  
  roles:
    - role: lean_delivery.java
        java_distribution: oracle_java
        java_package: jre
        java_major_version: 8
        transport: s3
        transport_s3_bucket: java-s3-bucket
        transport_s3_path: /java/jre-8u181-linux-x64.tar.gz
```

### Installing SAPJVM 8 from sapjvm-fallback:

```yaml
- name: Install sapjvm
  hosts: all

  roles:
    - role: lean_delivery.java
      java_distribution: sapjvm
      transport: fallback
      java_major_version: 8
```

### Installing Adoptium 8-openj9-jre from adoptium-fallback:

```yaml
- name: Install Adoptium
  hosts: all

  roles:
    - role: lean_delivery.java
      java_distribution: adoptium
      transport: fallback
      java_package: jre
      adoptium_impl: openj9
      java_major_version: 8
```

### Installing SapMachine sapmachine-jre-10 from sapmachine-fallback:

```yaml
- name: Install SapMachine
  hosts: all

  roles:
    - role: lean_delivery.java
      java_distribution: sapmachine
      transport: fallback
      java_package: jre
      java_major_version: 10
```
### Installing Alibaba Dragonwell 8 from dragonwell8-fallback:

```yaml
- name: Install Alibaba Dragonwell8
  hosts: all

  roles:
    - role: lean_delivery.java
      java_distribution: dragonwell8
      transport: fallback
      java_major_version: 8
```

License
-------

Apache

Author Information
------------------

authors:
  - Lean Delivery Team <team@lean-delivery.com>
