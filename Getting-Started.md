
[Introduction](#introduction)

[0.3 series](#0.3-series)

[0.4 series](#0.4-series)

[Checking out](#checking-out)

___________________________


### Introduction

**NOTE: Current public code is outdated. Latest code is in a private repository, when project reaches a sufficient level of stability we will merge changes into the public repo. We keep this wiki updated, though, so you can get an idea of how the project will look like. We are also gradually releasing dependencies which are listed in the <a href="https://github.com/opendatatrentino/OpenDataRise" target="_blank">project README</a>**

Project is currently split into two series [0.3](#0.3-series) and [0.4](#0.4-series):


#### 0.3 series

Holds versions of ODR that somewhat work with a dozen of different types of CSV datasets.

**JDK**:  >= 1.7 (either OpenJDK or Oracle JDK)

**Maven**: 3.3.9 (maybe versions >= 3.1.0 work as well)

**IDE** : ODR and dependencies can be edited both with Netbeans 8.1 or Eclipse Mars

In particular, there are:

- `branch-0.3`: holds _0.3.x_ series with clean commits
- `dev-0.3`: holds _0.3.x_ series with possibly unclean commits, it's used for testing features and integration

#### 0.4 series

Holds a more modular version of ODR with several improvements addressing maintainability of the system. Currently it's very experimental and may not even compile.

**JDK**:  >= 1.7 (either OpenJDK or Oracle JDK)

**Maven**: 3.3.9 (maybe versions >= 3.1.0 work as well)

**IDE**: ODR and dependencies are edited best with Eclipse Mars, as with Netbeans we got problems editing dependencies with annotations, see <a href="https://github.com/opendatatrentino/tod-commons/wiki#ide-setup" target="_blank"> tod-commons wiki </a> for more info.


- `master`: holds _0.4.x_ series with clean commits
- `dev`: holds _0.4.x_ series with possibly unclean commits, it's used for testing features and integration


### Getting started


1) Clone from private repository for latest code:

```bash
git clone PUT_REPO_ADDRESS
```


2) Checkout the branch you want to use, for es. `branch-0.3`:


```bash
git checkout branch-0.3
```

3) Follow documentation written inside the branch code in file `docs/devs/README.md`





