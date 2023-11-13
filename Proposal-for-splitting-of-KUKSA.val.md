There is a new Github organization [eclipse-kuksa](https://github.com/eclipse-kuksa). Over time it is proposed that content in this repository shall be moved to one or more new repositories in the new organization. This page proposes a possible split

## General idea

* Create one repo `kuksa-common` where we put artifacts that typically are shared, `*.proto`, VSS-data in JSON format, JWT example tokens, example TLS keys/certs. Applications (Broker, Server, Feeders/Providers, Services) in other repos can then decide if they want to include `kuksa-common` as submodule or clone wanted version as part of the build process, or if necessary just copy the relevant files
* Create one repo `kuksa-doc` for general documentation on the KUKSA.val solution. Like general security concept, deployment concept, and so on. Shall as much a possible refer to more detailed information in other repositories
* Create one repo `kuksa-test`for integration tests

This would give a logical dependency grpah like below:

```mermaid
flowchart LR
    kuksadoc[kuksa-doc]
    kuksatest[kuksa-test]
    kuksacommon[kuksa-common]
    databroker[kuksa-databroker]
    client[kuksa-client]
    dbcfeeder[kuksa-dbcfeeder]
    gpsfeeder[kuksa-gpsfeeder]
    databroker-->kuksacommon
    client-->kuksacommon
    dbcfeeder-->client
    gpsfeeder-->client
    dbcfeeder-->kuksacommon
    gpsfeeder-->kuksacommon
    kuksadoc-->client
    kuksadoc-->databroker
    kuksadoc-->kuksacommon
    kuksadoc-->dbcfeeder
    kuksadoc-->gpsfeeder
    kuksatest-->client
    kuksatest-->databroker
    kuksatest-->kuksacommon
    kuksatest-->dbcfeeder
    kuksatest-->gpsfeeder
    kuksadoc-->kuksatest
```

## Suggested Move

Folder   | Suggested new repo | Comment / Used By
---------|--------------------|------------------
data/vss-core | kuksa-common | 
doc | kuksa-doc | Only general and basic information, detailed documentation for applications shall exist in the same repo as the application
jwt | kuksa-common
kuksa_databroker (except *.proto) | [kuksa-databroker](https://github.com/eclipse-kuksa/kuksa-databroker) |
kuksa_databroker (*.proto only) | kuksa-common |
kuksa-client | kuksa-python-sdk | Call our "libs" SDK (might still decide later to split out cli client, but for now consider it an SDK tool/example
kuksa-val-server | kuksa-val-server | Seb: Might not migrate it at all, just archive at old position?
Kuksa_apps (s3) | kuksa-s3-app | Or do we want to see this as a service, e.g. kuksa-s3-service
Kuksa_apps (node red) | kuksa-node-red-app | Or do we want to see this as a service, e.g. kuksa-node-red-service: Seb:Might potentially into kuksa-viss when adapted to databroker (I do think we will only do the websocket thingies there, as that is possible with vanilla node.red, GRPC would mean writing cusotm nodejs modukes). Maybe have legacy in val-server
kuksa_go_client | kuksa-go-sdk | follow same pattern as python
proto | kuksa-common
test | kuksa-test | Repo for general integration tests involving multiple components

### Things to decide

* Do we want separate repos for JSON, certificates, proto or a joint one?

## Strategy for moving
 
1. First create new repos for content that are shared by multiple applications like Proto files, example certificates. At this time do not delete anything from this repo
2. Start moving applications. When CI works for the component in the location add a prominent "deprecation" note in corresponding READMEs in this repo.
3. Move strategy is by taking a snapshot of latest master/main, i.e. old tags will not be moved. The new repos shall be refactored to use Proto/VSS/JWT from shared repo rather than from local copies
4. Keep the old repo (i.e. this repo) open for 6 months for critical bug fixes (if any) and or backports of new functionality. This is to give downstream projects some time to move to the new structure  
5. After 6 months put this repo in read-only-mode

## How to move

Follow this [manual](https://docs.github.com/en/get-started/using-git/splitting-a-subfolder-out-into-a-new-repository)

```
git clone https://github.com/newren/git-filter-repo
```

Example below showing how to extract common parts from kuksa.val

```
mkdir migration
cd migration
git clone https://github.com/eclipse/kuksa.val
cd kuksa.val/
~/git-filter-repo/git-filter-repo --path .github/workflows/pre-commit.yml --path .github/workflows/check_license.yml --path README.md --path .pre-commit-config.yaml --path data --path CONTRIBUTING.md --path LICENSE --path .flake8 --path jwt --path kuksa_certificates

erik@debian4:~/migration/kuksa.val$ git status
On branch master
nothing to commit, working tree clean

erik@debian4:~/migration/kuksa.val$ ls -la
total 56
drwxr-xr-x 7 erik erik  4096 Oct 26 14:17 .
drwxr-xr-x 3 erik erik  4096 Oct 26 13:56 ..
-rw-r--r-- 1 erik erik   890 Oct 26 13:56 CONTRIBUTING.md
drwxr-xr-x 3 erik erik  4096 Oct 26 13:56 data
-rw-r--r-- 1 erik erik    31 Oct 26 13:56 .flake8
drwxr-xr-x 9 erik erik  4096 Oct 26 14:19 .git
drwxr-xr-x 3 erik erik  4096 Oct 26 14:17 .github
drwxr-xr-x 2 erik erik  4096 Oct 26 13:56 jwt
drwxr-xr-x 3 erik erik  4096 Oct 26 13:56 kuksa_certificates
-rw-r--r-- 1 erik erik 11356 Oct 26 13:56 LICENSE
-rw-r--r-- 1 erik erik   503 Oct 26 13:56 .pre-commit-config.yaml
-rw-r--r-- 1 erik erik  2779 Oct 26 13:56 README.md

```

```
~/git-filter-repo/git-filter-repo --path .github/workflows/pre-commit.yml --path .github/workflows/check_license.yml --path README.md --path .pre-commit-config.yaml --path data --path CONTRIBUTING.md --path LICENSE --path .flake8 --path jwt --path kuksa_certificates --path doc/KUKSA.val_data_broker/authorization.md
```

Then do whatever movement/editing of files as needed

## Moving kuksa-client

```
erik@debian4:~/migration/kuksa.val$ ~/git-filter-repo/git-filter-repo --path .github/workflows/pre-commit.yml --path .github/workflows/check_license.yml --path .github/workflows/kuksa-client.yml --path README.md --path .pre-commit-config.yaml  --path CONTRIBUTING.md --path LICENSE --path .flake8 --path kuksa-client
```
