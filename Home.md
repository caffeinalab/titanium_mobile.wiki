We provide a pre-built SDK with new features of bugfixes in the meantime that Appceleator approves our/others PR.

## Naming 

The naming of the SDK is `[ORIGINALVERSION].CAFFEINA-[REVISION]`. The URL of each build is `https://s3-eu-west-1.amazonaws.com/caffeina/tisdk/mobilesdk-[SDK]-osx.zip`

Each *revision* version has its own branch named `MAJ_MN_REV_CAFFEINA` and its checkout-ed from the respective branch (`MAJ_MIN_X`) at its tag `MAJ_MIN_REV_GA`.
Each `patch` appends `-PATCH` (incremental, from `1`) to the version.

#### Please note that all features added / issues fixed in a previous release are kept in the newest versions

--

## Branch `5_5_0_CAFFEINA`

### 5.5.0-CAFFEINA-1

**URL**: [https://s3-eu-west-1.amazonaws.com/caffeina/tisdk/mobilesdk-5.5.0.CAFFEINA-1-osx.zip](https://s3-eu-west-1.amazonaws.com/caffeina/tisdk/mobilesdk-5.5.0.CAFFEINA-1-osx.zip)

**Release Date**: 29 Sep 2016

#### New features

* iOS: Expose SystemAlert - [https://jira.appcelerator.org/browse/TIMOB-5436](https://jira.appcelerator.org/browse/TIMOB-5436)
* iOS: Expose properties to hide the navbar - [https://jira.appcelerator.org/browse/TIMOB-23684](https://jira.appcelerator.org/browse/TIMOB-23684)
* iOS: Expose statusBarBackgroundColor - [https://jira.appcelerator.org/browse/TIMOB-23691](https://jira.appcelerator.org/browse/TIMOB-23691)

#### Issues closed

* Empty Entitlements when building for dist-adhoc or dist-appstore - [https://github.com/appcelerator/titanium_mobile/pull/8403](https://github.com/appcelerator/titanium_mobile/pull/8403)

--

## Branch `5_2_2_CAFFEINA`

### 5.2.2.CAFFEINA-1

**URL**: [https://s3-eu-west-1.amazonaws.com/caffeina/tisdk/mobilesdk-5.2.2.CAFFEINA-1-osx.zip](https://s3-eu-west-1.amazonaws.com/caffeina/tisdk/mobilesdk-5.2.2.CAFFEINA-1-osx.zip)

**Release Date**: 3 May 2016

#### New features

*  iOS: Support for `selected` event on TabGroup when tab already selected - [https://jira.appcelerator.org/browse/TIMOB-20157](https://jira.appcelerator.org/browse/TIMOB-20157)

#### Issues closed

* Android 6.0 (Post 5.2.0 SDK): java.io.FileNotFoundException: open failed: ENOENT (No such file or directory) - [https://jira.appcelerator.org/browse/TIMOB-20470](https://jira.appcelerator.org/browse/TIMOB-20470)
* Android 6.0: writing to applicationDataDirectory fails without External storage permissions - [https://jira.appcelerator.org/browse/TIMOB-20440](https://jira.appcelerator.org/browse/TIMOB-20440)
* iOS: Ti.App.getArguments failing after opening app from spotlight Search - [https://jira.appcelerator.org/browse/TIMOB-20183](https://jira.appcelerator.org/browse/TIMOB-20183)

### 5.2.2.CAFFEINA-2

*Removed due instability*

## 5.2.2.CAFFEINA-3

**URL**: [https://s3-eu-west-1.amazonaws.com/caffeina/tisdk/mobilesdk-5.2.2.CAFFEINA-3-osx.zip](https://s3-eu-west-1.amazonaws.com/caffeina/tisdk/mobilesdk-5.2.2.CAFFEINA-3-osx.zip)

**Release Date**: 24 Aug 2016

#### New features

* Refactored calendar module - [https://jira.appcelerator.org/browse/AC-3654](https://jira.appcelerator.org/browse/AC-3654)

#### Issues closed

No new issues closed
