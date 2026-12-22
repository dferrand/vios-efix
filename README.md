_Last update: 2026/12/22_

# VIOS efix

List of efix to install on VIOS by version.

## 4.1.3.0

| Release | EOS | Next SP |
| ------- | --- | ------- |
| 2026.12.04 | 2029.12.31 | 2027.07.16 |

| efix | download | note |
| ---- | -------- | ---- |
| ~~[python advisory 23](https://aix.software.ibm.com/aix/efixes/security/python_advisory23.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix23.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 24 |
| [rpm advisory 6](https://aix.software.ibm.com/aix/efixes/security/rpm_advisory6.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/rpm_fix6.tar) | Installs with updateios |
| [java_dec2026 advisory](https://aix.software.ibm.com/aix/efixes/security/java_dec2026_advisory.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/java_dec2026_fix.tar) | Installs with updateios |
| [perl advisory 17](https://aix.software.ibm.com/aix/efixes/security/perl_advisory17.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/perl_fix17.tar) | Installs with updateios. Use perl.rte.5.42.0.1, added on 2026/12/18 |
| [python advisory 24](https://aix.software.ibm.com/aix/efixes/security/python_advisory24.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/python_fix24.tar) | Installs with updateios |
| [rsyslog advisory 3](https://aix.software.ibm.com/aix/efixes/security/rsyslog_advisory3.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/rsyslog_fix3.tar) | Only applies if rsyslog.base is installed (not the case by default). Installs with updateios |

## 4.1.2.20

| Release | EOS | Next SP |
| ------- | --- | ------- |
| 2026.08.14 | 2028.12.31 | 2027.02.26 |

| efix | download | note |
| ---- | -------- | ---- |
| ~~[openssh advisory 22](https://aix.software.ibm.com/aix/efixes/security/openssh_advisory22.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/openssh_fix22.tar)~~ | Superseded by advisory 23 |
| ~~[python advisory 21](https://aix.software.ibm.com/aix/efixes/security/python_advisory21.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix21.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 22 |
| ~~[perl advisory 14](https://aix.software.ibm.com/aix/efixes/security/perl_advisory14.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix14.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 15 |
| ~~[openssl advisory 49](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory49.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix49.tar)~~ | ~~⚠️ Fix was updated on 2026/10/09, make sure to download and apply the new one~~ Superseded by advisory 50 |
| [postgres advisory 2](https://aix.software.ibm.com/aix/efixes/security/postgres_advisory2.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/postgres_fix2.tar) | Installs with updateios |
| ~~[rsyslog advisory 2](https://aix.software.ibm.com/aix/efixes/security/rsyslog_advisory2.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/rsyslog_fix2.tar)~~ | ~~Only applies if rsyslog.base is installed (not the case by default)~~ Superseded by advisory 3 |
| ~~[rpm advisory 5](https://aix.software.ibm.com/aix/efixes/security/rpm_advisory5.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/rpm_fix5.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 6 |
| [java_oct2026 advisory](https://aix.software.ibm.com/aix/efixes/security/java_oct2026_advisory.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/java_oct2026_fix.tar) | Installs with updateios |
| ~~[python advisory 22](https://aix.software.ibm.com/aix/efixes/security/python_advisory22.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix22.tar)~~ | ~~Installs with updateios. Use python-3.11.17.0.tar.Z on 4.1.0 to 4.1.2: python-3.14.8.0.tar.Z is built for 4.1.3, which is not released yet~~ Superseded by advisory 23 |
| [libxml2 advisory 12](https://aix.software.ibm.com/aix/efixes/security/libxml2_advisory12.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/libxml2_fix12.tar) | ⚠️ Fix was updated on 2026/11/12, first ifix was incomplete, re-download and reinstall |
| [ntp_tmux advisory 15](https://aix.software.ibm.com/aix/efixes/security/ntp_tmux_advisory15.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/ntp_tmux_fix15.tar) | Installs with updateios |
| [openssl advisory 50](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory50.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix50.tar) |  |
| [openssl advisory 51](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory51.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix51.tar) |  |
| ~~[bind advisory 31](https://aix.software.ibm.com/aix/efixes/security/bind_advisory31.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/bind_fix31.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 32 |
| [bind advisory 32](https://aix.software.ibm.com/aix/efixes/security/bind_advisory32.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/bind_fix32.tar) | Only applies if bind.rte is installed (not the case by default). Installs with updateios |
| ~~[perl advisory 15](https://aix.software.ibm.com/aix/efixes/security/perl_advisory15.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix15.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 16 |
| ~~[python advisory 23](https://aix.software.ibm.com/aix/efixes/security/python_advisory23.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix23.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 24 |
| [openssh advisory 23](https://aix.software.ibm.com/aix/efixes/security/openssh_advisory23.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/openssh_fix23.tar) |  |
| [aix_vios advisory 2](https://aix.software.ibm.com/aix/efixes/security/aix_vios_advisory2.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/aix_vios_advisory2.tar) |  |
| ~~[perl advisory 16](https://aix.software.ibm.com/aix/efixes/security/perl_advisory16.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix16.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 17 |
| [rpm advisory 6](https://aix.software.ibm.com/aix/efixes/security/rpm_advisory6.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/rpm_fix6.tar) | Installs with updateios |
| [java_dec2026 advisory](https://aix.software.ibm.com/aix/efixes/security/java_dec2026_advisory.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/java_dec2026_fix.tar) | Installs with updateios |
| [perl advisory 17](https://aix.software.ibm.com/aix/efixes/security/perl_advisory17.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/perl_fix17.tar) | Installs with updateios |
| [python advisory 24](https://aix.software.ibm.com/aix/efixes/security/python_advisory24.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/python_fix24.tar) | Installs with updateios |
| [rsyslog advisory 3](https://aix.software.ibm.com/aix/efixes/security/rsyslog_advisory3.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/rsyslog_fix3.tar) | Only applies if rsyslog.base is installed (not the case by default). Installs with updateios |

## 4.1.2.10

### ⚠️ About 150 CVEs have been fixed in 4.1.2.20, IBM strongly recommends addressing those vulnerabilities, see [bulletin](https://aix.software.ibm.com/aix/efixes/security/aix_vios_advisory.asc).

| Release | EOS | Next SP |
| ------- | --- | ------- |
| 2026.07.17 | 2028.12.31 | 2027.02.26 |

| efix | download | note |
| ---- | -------- | ---- |
| [openssl advisory 48](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory48.asc) | [download](https://www-01.ibm.com/marketing/iwm/iwm/web/pickUrxNew.do?source=aixbp&S_PKG=openssl) | Installs with updateios. Warning, first download in the list is version 3.5.0.1000 which is a tech preview, download version 3.0.21.1000 instead. |
| ~~[openssh advisory 20](https://aix.software.ibm.com/aix/efixes/security/openssh_advisory20.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/openssh_fix20.tar)~~ | Superseded by advisory 21 |
| [openssh advisory 21](https://aix.software.ibm.com/aix/efixes/security/openssh_advisory21.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/openssh_fix21.tar) | |
| ~~[python advisory 20](https://www.ibm.com/support/pages/node/7280096?myns=swgother&mynp=OCSSPHKW&mynp=OCSWG10&mync=E&cm_sp=swgother-_-OCSSPHKW-OCSWG10-_-E)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix20.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 21 |
| ~~[python advisory 21](https://aix.software.ibm.com/aix/efixes/security/python_advisory21.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix21.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 22 |
| ~~[perl advisory 14](https://aix.software.ibm.com/aix/efixes/security/perl_advisory14.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix14.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 15 |
| ~~[openssl advisory 49](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory49.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix49.tar)~~ | ~~⚠️ Fix was updated on 2026/10/09, make sure to download and apply the new one. openssl advisory 48 must be installed first, advisory 49 does not supersed advisory 48!~~ Superseded by advisory 50 |
| [postgres advisory 2](https://aix.software.ibm.com/aix/efixes/security/postgres_advisory2.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/postgres_fix2.tar) | Installs with updateios |
| ~~[rsyslog advisory 2](https://aix.software.ibm.com/aix/efixes/security/rsyslog_advisory2.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/rsyslog_fix2.tar)~~ | ~~Only applies if rsyslog.base is installed (not the case by default)~~ Superseded by advisory 3 |
| ~~[rpm advisory 5](https://aix.software.ibm.com/aix/efixes/security/rpm_advisory5.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/rpm_fix5.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 6 |
| [java_oct2026 advisory](https://aix.software.ibm.com/aix/efixes/security/java_oct2026_advisory.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/java_oct2026_fix.tar) | Installs with updateios |
| ~~[python advisory 22](https://aix.software.ibm.com/aix/efixes/security/python_advisory22.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix22.tar)~~ | ~~Installs with updateios. Use python-3.11.17.0.tar.Z on 4.1.0 to 4.1.2: python-3.14.8.0.tar.Z is built for 4.1.3, which is not released yet~~ Superseded by advisory 23 |
| [libxml2 advisory 12](https://aix.software.ibm.com/aix/efixes/security/libxml2_advisory12.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/libxml2_fix12.tar) | ⚠️ Fix was updated on 2026/11/12, first ifix was incomplete, re-download and reinstall |
| [ntp_tmux advisory 15](https://aix.software.ibm.com/aix/efixes/security/ntp_tmux_advisory15.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/ntp_tmux_fix15.tar) | Installs with updateios |
| [openssl advisory 50](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory50.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix50.tar) | openssl advisory 48 must be installed first, advisory 50 does not supersed advisory 48! |
| [openssl advisory 51](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory51.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix51.tar) | openssl advisory 48 must be installed first, advisory 51 does not supersede advisory 48! |
| ~~[bind advisory 31](https://aix.software.ibm.com/aix/efixes/security/bind_advisory31.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/bind_fix31.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 32 |
| [bind advisory 32](https://aix.software.ibm.com/aix/efixes/security/bind_advisory32.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/bind_fix32.tar) | Only applies if bind.rte is installed (not the case by default). Installs with updateios |
| ~~[perl advisory 15](https://aix.software.ibm.com/aix/efixes/security/perl_advisory15.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix15.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 16 |
| ~~[python advisory 23](https://aix.software.ibm.com/aix/efixes/security/python_advisory23.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix23.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 24 |
| ~~[perl advisory 16](https://aix.software.ibm.com/aix/efixes/security/perl_advisory16.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix16.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 17 |
| [rpm advisory 6](https://aix.software.ibm.com/aix/efixes/security/rpm_advisory6.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/rpm_fix6.tar) | Installs with updateios |
| [java_dec2026 advisory](https://aix.software.ibm.com/aix/efixes/security/java_dec2026_advisory.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/java_dec2026_fix.tar) | Installs with updateios |
| [perl advisory 17](https://aix.software.ibm.com/aix/efixes/security/perl_advisory17.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/perl_fix17.tar) | Installs with updateios |
| [python advisory 24](https://aix.software.ibm.com/aix/efixes/security/python_advisory24.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/python_fix24.tar) | Installs with updateios |
| [rsyslog advisory 3](https://aix.software.ibm.com/aix/efixes/security/rsyslog_advisory3.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/rsyslog_fix3.tar) | Only applies if rsyslog.base is installed (not the case by default). Installs with updateios |

## 4.1.2.0

### ⚠️ About 150 CVEs have been fixed in 4.1.2.20, IBM strongly recommends addressing those vulnerabilities, see [bulletin](https://aix.software.ibm.com/aix/efixes/security/aix_vios_advisory.asc).

| Release | EOS | Next SP |
| ------- | --- | ------- |
| 2025.12.05 | 2028.12.31 | 2026.07.17 |


| efix | download | note |
| ---- | -------- | ---- |
| ~~[libxml2 advisory 10](https://aix.software.ibm.com/aix/efixes/security/libxml2_advisory10.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/libxml2_fix10.tar)~~| Superseded by advisory 11 |
| [Xorg advisory 5](https://aix.software.ibm.com/aix/efixes/security/xorg_advisory5.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/xorg_fix5.tar)||
| ~~[bind advisory 29](https://aix.software.ibm.com/aix/efixes/security/bind_advisory29.asc)~~| ~~[download](https://aix.software.ibm.com/aix/efixes/security/bind_fix29.tar)~~| ~~Only applies if bind.rte is installed (not the case by default)~~ Superseded by advisory 30 |
| ~~[perl advisory 12](https://aix.software.ibm.com/aix/efixes/security/perl_advisory12.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix12.tar)~~| ~~Installs with updateios~~ Superseded by advisory 13 |
| ~~[openssh advisory 20](https://aix.software.ibm.com/aix/efixes/security/openssh_advisory20.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/openssh_fix20.tar)~~ | Superseded by advisory 21 |
| ~~[openssl advisory 45](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory45.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix45.tar)~~| Superseded by advisory 46|
| ~~[openssl advisory 46](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory46.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix46.tar)~~| Superseded by advisory 47|
| ~~[perl advisory 13](https://aix.software.ibm.com/aix/efixes/security/perl_advisory13.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix13.tar)~~| ~~Installs with updateios~~ Superseded by advisory 14 |
| ~~[python advisory 18](https://aix.software.ibm.com/aix/efixes/security/python_advisory18.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix18.tar)~~| ~~Installs with updateios~~  Superseded by advisory 19|
| ~~[postgres_advisory](https://aix.software.ibm.com/aix/efixes/security/postgres_advisory.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/postgres_fix.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 2 |
| [IBM.SoftwareRM memory leak](https://www.ibm.com/support/pages/node/7262728) | [download](https://aix.software.ibm.com/aix/ifixes/ij57520/) | Only needed if HMC is connected to a CMC that is part of a PEP 2.0 |
| ~~[python advisory 19](https://www.ibm.com/support/pages/node/7269653?myns=swgother&mynp=OCSWG10&mynp=OCSSPHKW&mync=E&cm_sp=swgother-_-OCSWG10-OCSSPHKW-_-E)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix19.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 20 |
| ~~[openssl advisory 47](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory47.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix47.tar)~~ | Superseded by advisory 48 |
| ~~[libxml2 advisory 11](https://aix.software.ibm.com/aix/efixes/security/libxml2_advisory11.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/libxml2_fix11.tar)~~ | Superseded by advisory 12 |
| [openssh advisory 21](https://aix.software.ibm.com/aix/efixes/security/openssh_advisory21.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/openssh_fix21.tar) | |
| [bind advisory 30](https://aix.software.ibm.com/aix/efixes/security/bind_advisory30.asc)| [download](https://aix.software.ibm.com/aix/efixes/security/bind_fix30.tar)| Only applies if bind.rte is installed (not the case by default). Installs with updateios |
| ~~[bind advisory 31](https://aix.software.ibm.com/aix/efixes/security/bind_advisory31.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/bind_fix31.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 32 |
| ~~[python advisory 20](https://www.ibm.com/support/pages/node/7280096?myns=swgother&mynp=OCSSPHKW&mynp=OCSWG10&mync=E&cm_sp=swgother-_-OCSSPHKW-OCSWG10-_-E)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix20.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 21 |
| [openssl advisory 48](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory48.asc) | [download](https://www-01.ibm.com/marketing/iwm/iwm/web/pickUrxNew.do?source=aixbp&S_PKG=openssl) | Installs with updateios. Warning, first download in the list is version 3.5.0.1000 which is a tech preview, download version 3.0.21.1000 instead. |
| [zlib advisory 3](https://aix.software.ibm.com/aix/efixes/security/zlib_advisory3.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/zlib_fix3.tar) | |
| ~~[python advisory 21](https://aix.software.ibm.com/aix/efixes/security/python_advisory21.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix21.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 22 |
| ~~[perl advisory 14](https://aix.software.ibm.com/aix/efixes/security/perl_advisory14.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix14.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 15 |
| ~~[openssl advisory 49](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory49.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix49.tar)~~ | ~~⚠️ Fix was updated on 2026/10/09, make sure to download and apply the new one. openssl advisory 48 must be installed first, advisory 49 does not supersed advisory 48!~~ Superseded by advisory 50 |
| [postgres advisory 2](https://aix.software.ibm.com/aix/efixes/security/postgres_advisory2.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/postgres_fix2.tar) | Installs with updateios |
| ~~[rsyslog advisory 2](https://aix.software.ibm.com/aix/efixes/security/rsyslog_advisory2.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/rsyslog_fix2.tar)~~ | ~~Only applies if rsyslog.base is installed (not the case by default)~~ Superseded by advisory 3 |
| ~~[rpm advisory 5](https://aix.software.ibm.com/aix/efixes/security/rpm_advisory5.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/rpm_fix5.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 6 |
| [java_oct2026 advisory](https://aix.software.ibm.com/aix/efixes/security/java_oct2026_advisory.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/java_oct2026_fix.tar) | Installs with updateios |
| ~~[python advisory 22](https://aix.software.ibm.com/aix/efixes/security/python_advisory22.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix22.tar)~~ | ~~Installs with updateios. Use python-3.11.17.0.tar.Z on 4.1.0 to 4.1.2: python-3.14.8.0.tar.Z is built for 4.1.3, which is not released yet~~ Superseded by advisory 23 |
| [libxml2 advisory 12](https://aix.software.ibm.com/aix/efixes/security/libxml2_advisory12.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/libxml2_fix12.tar) | ⚠️ Fix was updated on 2026/11/12, first ifix was incomplete, re-download and reinstall |
| [ntp_tmux advisory 15](https://aix.software.ibm.com/aix/efixes/security/ntp_tmux_advisory15.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/ntp_tmux_fix15.tar) | Installs with updateios |
| [openssl advisory 50](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory50.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix50.tar) | openssl advisory 48 must be installed first, advisory 50 does not supersed advisory 48! |
| [openssl advisory 51](https://aix.software.ibm.com/aix/efixes/security/openssl_advisory51.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/openssl_fix51.tar) | openssl advisory 48 must be installed first, advisory 51 does not supersede advisory 48! |
| [bind advisory 32](https://aix.software.ibm.com/aix/efixes/security/bind_advisory32.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/bind_fix32.tar) | Only applies if bind.rte is installed (not the case by default). Installs with updateios |
| ~~[perl advisory 15](https://aix.software.ibm.com/aix/efixes/security/perl_advisory15.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix15.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 16 |
| ~~[python advisory 23](https://aix.software.ibm.com/aix/efixes/security/python_advisory23.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/python_fix23.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 24 |
| ~~[perl advisory 16](https://aix.software.ibm.com/aix/efixes/security/perl_advisory16.asc)~~ | ~~[download](https://aix.software.ibm.com/aix/efixes/security/perl_fix16.tar)~~ | ~~Installs with updateios~~ Superseded by advisory 17 |
| [rpm advisory 6](https://aix.software.ibm.com/aix/efixes/security/rpm_advisory6.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/rpm_fix6.tar) | Installs with updateios |
| [java_dec2026 advisory](https://aix.software.ibm.com/aix/efixes/security/java_dec2026_advisory.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/java_dec2026_fix.tar) | Installs with updateios |
| [perl advisory 17](https://aix.software.ibm.com/aix/efixes/security/perl_advisory17.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/perl_fix17.tar) | Installs with updateios |
| [python advisory 24](https://aix.software.ibm.com/aix/efixes/security/python_advisory24.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/python_fix24.tar) | Installs with updateios |
| [rsyslog advisory 3](https://aix.software.ibm.com/aix/efixes/security/rsyslog_advisory3.asc) | [download](https://aix.software.ibm.com/aix/efixes/security/rsyslog_fix3.tar) | Only applies if rsyslog.base is installed (not the case by default). Installs with updateios |
