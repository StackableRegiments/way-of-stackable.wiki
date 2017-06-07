# MeTL

## Saint Leo University

### Production 

#### SLU Prod (*metl-prod-slu (slu-prd-aurora)*) @ [whiteboard.saintleo.edu](https://whiteboard.saintleo.edu)
Current production environment.  Uses `slubeta` database.

#### MeTL -> Whiteboard (*metl-redirector-prod-slu*) @ [metl.saintleo.edu](https://metl.saintleo.edu)
Apache redirector from metl.saintleo.edu to whiteboard.lionsshare.saintleo.edu.

#### Dev MeTL (*metl2011-server-slu (devmetl.saintleo.edu)*) @ [devmetl.saintleo.edu:8443](https://devmetl.saintleo.edu:8443)
SLU alpha group's prod server.  Contains data from 2014.

#### C# client host (*metl2011-setup-prod-slu (setup & installers)*) @ [setup.stackableregiments.com/windowsClients/sluBeta](http://setup.stackableregiments.com/windowsClients/sluBeta)
SLU alpha group's host for distributing the C# client.

### Test

#### D2L Test (*metl-test-slu (d2l-metl-test)*) @ [d2l-metl-test.stackableregiments.com](https://d2l-metl-test.stackableregiments.com) 
Current test environment.  Uses `metltest` database.

### Deprecated

- integration_dropbox

## Other Clients

### Production

#### Training (*metl-prod-training*) @ [training.stackableregiments.com](https://training.stackableregiments.com)
Current production environment for non-SLU clients (no support contract).  Uses `training_stackable` database.

#### Demo (*metl2011-demo*) @ [demo.stackableregiments.com](https://demo.stackableregiments.com)
Web client and C# stack for 2014 version.

### Staging

#### C# client host (*metl2011-setup-staging*) @ ip address only
Test host for distributing the C# client.

## Stackable Regiments

### Production

#### Quacker (*quacker*) @ [quacker.stackableregiments.com](https://quacker.stackableregiments.com)
Component endpoint monitoring via many protocols.  Status visible via HTML.  Alerts sent via email and SMS.

#### MeTL Website redirector (*metl-redirector-website*) @ [metl.stackableregiments.com](https://metl.stackableregiments.com)
Apache redirector: metl.stackableregiments.com to stackableregiments.github.io/analyticalmetlx

### Demo

#### Symposium (*metl-symposium*) @ [symposium.stackableregiments.com](https://symposium.stackableregiments.com)
???  Uses `symposium` database.

#### Future (*metl-future*) @ [future.stackableregiments.com](https://future.stackableregiments.com)
Demo of future capabilities, from `future` git branch.

### Operations

#### Bastion Jumpboxes (*jumpbox-[name]*)
Used as a bridge to other servers.  Disabled when not in use.

#### Build (*build*)
Internal build server, for producing deployable artifacts.  Disabled when not in use.

#### Tsung (*tsung*)
Load tester.  Disabled when not in use.

### Deprecated

- MemoryTestBuild
- metl-importTest
- MigratorDedicatedDisk
- upgradedSecurityJetty