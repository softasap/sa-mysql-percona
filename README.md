sa-mysql-percona
================

[![CI](https://github.com/softasap/sa-mysql-percona/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/softasap/sa-mysql-percona/actions/workflows/ci.yml)

Drop-in sa-mysql compatible repository that installs Percona Server for MySQL - a free, fully compatible, enhanced, 
open source drop-in replacement for MySQL that provides superior performance, scalability and instrumentation.

Example of usage (all parameters are optional)

Simple

```YAML
  roles:
    - {
        role: "sa-mysql-percona"
      }
```

Advanced:


```YAML

  roles:
    - {
        role: "sa-mysql-percona",
        mysql_root_user: root,
        mysql_root_password: "Devroot1!",
        percona_release: "8.4",
        mysql_databases:
        - name: app_db
          encoding: utf8mb4
          collation: utf8mb4_general_ci
        mysql_users:
        - name: app_user
          host: "%"
          password: dYud8LHBBptGN96LSn0e
          priv: "app_db.*:ALL"
      }

```

Series selector
---------------

`percona_release` picks the Percona Server series installed from
repo.percona.com:

* `"8.4"` (default) - Percona Server 8.4 LTS
* `"9.7"` - Percona Server 9.7 LTS

Percona Server 8.0 reached End of Life on 01-Apr-2026 and Percona Server
5.7 on 01-Oct-2023; both series were moved by Percona into a paid
post-EOL private repository and are no longer published to the public
repository (the legacy role effectively installed EOL 5.7 packages, or
nothing at all on newer distributions). Legacy values `5.5`/`5.6`/`5.7`
and `8.0` are no longer valid selectors.

Supported platforms (tested matrix): Ubuntu 22.04/24.04, Debian 12/13,
RHEL 9 clones (Rocky Linux 9). Alpine is not supported - Percona
publishes no musl/apk packages.

Root password handling
----------------------

Debian/Ubuntu: the role preseeds the `percona-server-server` debconf
questions (`root-pass`/`re-root-pass`) before the package install;
the deb initializes the datadir with `mysqld --initialize-insecure`
and applies the preseeded password itself.

RHEL/Rocky: the rpm initializes on first service start (temporary root
password written to /var/log/mysqld.log); the role extracts it and
replaces it with `mysql_root_password`.

The legacy root password default `devroot` was bumped to `Devroot1!`
(Percona 8.x installs validate_password by default - a dictionary-grade
password fails the install).

Hardening
---------

With `option_harden_mysql: true` (default) the legacy expect-driven
`secure_mysql_bash` flow is replaced by idempotent SQL: anonymous
accounts removed, remote root forbidden, `test` database and its grants
dropped. The `templates/harden/*` scripts were removed together with
their logic preserved in `tasks/tasks_mysql_harden.yml`.

Configuration patching
----------------------

The legacy `mycnf_base_properties` / `mycnf_extra_properties` lineinfile
interface is preserved; the patch target now follows the percona package
layout: `/etc/mysql/mysql.conf.d/mysqld.cnf` on Debian/Ubuntu (the old
`/etc/mysql/my.cnf` stub is gone from the 8.x debs), `/etc/my.cnf` on EL.

The legacy `libmysqlclient-dev` install was dropped: Percona 8.x ships
versioned `libperconaserverclient2X-dev` packages instead, and nothing
the role itself ships needs the client dev headers.

Usage with ansible galaxy workflow
----------------------------------

If you installed the sa-mysql-percona role using the command


`
   ansible-galaxy install softasap.sa-mysql-percona
`

the role will be available in the folder library/softasap.sa-mysql-percona
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa-mysql-percona"
       }

```

Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generat
