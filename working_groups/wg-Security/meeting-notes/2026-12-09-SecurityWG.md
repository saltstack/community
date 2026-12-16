# 2026-12-09 Security Working Group monthly meeting

## Attendees

* Barney Sowood (@barneysowood)
* Max Faxalv
* Jarred
* Sudipto Mukhopadhyay
* Kaliyan Selvaraj

## Agenda

* Vulnerability reports load
  * Acknowledgement of reports
  * Engagement with reporters
  * Anything the community can do?

* Remote client support
  * [Manage Salt master clusters #70656](https://github.com/saltstack/salt/pull/70656)

* Native packages
  * [Issue #70947](https://github.com/saltstack/salt/issues/70947)
  * [PR #70945](https://github.com/saltstack/salt/pull/70945)

* PQC key exchange support
  * [Issue #71034](https://github.com/saltstack/salt/issues/71034)
  * [PR #71035](https://github.com/saltstack/salt/pull/71035)

* Syndic as non-root
  * Doesn't work where there is also a minion on master
  * Syndic sharing config and directories with master *and* minion needs to change

* Any other issues?

## Notes

* Introductions

* Security vulnerability reports
  * Barney - issue of reporters not getting acknowledgements
  * Sudiptio - reports are being received/handled, volume has gone up significantly
  * Discussion of process for that - that is actively being worked on
  * Sudipto to come back with reponse on what expectations should be for reporters and info on changes to process (https://github.com/saltstack/salt/security/policy)

* Remote client support, clustering etc
  * Barney - not always clear what drivers are for features that involve large design decisions and have potential security impacts. Community just sees individual issues and PRs - not clear if features are being added to support Broadcom internal uses or for other reasons
  * SEP process didn't work particularly well, but was process for design discussion
  * Sudipto - we should discuss on discord and Broadcom will try to engage more on major changes with community
  * Would like to understand use cases from community, especially around clustering
