Tips to configure metrics.

## General Metric configuration
### Sources
When configuring sources it is helpful if the name describes both the source type and the location.
For instance, if you use an artefact stored in a GitLab pipeline job, give it the name: 
> results.json (on GitLab)
## Source Version
For all tools in your stack you want to validate if you are running the latest version.

While Quality-time is able to retrieve the current version of sources, it cannot determine if it is the latest.
The user should manually set the target (latest version of the software).
Most teams choose to ignore patch releases, e.g. the team does not want to be notified through Quality-time whenever there is a patch release available.

### Configuration
set the metric target to MAJOR.MINOR
So if the latest version of the software is 2.16.1 set it to 2.16

set the metric near target to MAJOR
So in our example this would be 2

### Comment
Because the configuration needs to be done manually, it is advised to set a reminder (this can be the calendar date metric) and put the following in the comment field (that can be found in the technical debt tab of the metric).
> \<div>
> \<a href="https://github.com/zaproxy/zaproxy/releases#:~:text=latest" target="_blank">Find the most recent version\</a>
> \</div>

Go to the respective repository of the tool (for instance on GitHub) and change the above URL maintaining the part after the \#

Below is a list of comments for commonly used sources tools

| Tool                       | Comment                                                                                                                                                                                                                                                   |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OWASP dependency-check     | \<div><br><br>\<a href="https://github.com/jeremylong/DependencyCheck/releases#:~:text=latest" target="_blank">VFind the most recent version\</a><br><br>\<p>Patch versions are ignored. Yellow = minor update, Rood = major update. \</p><br><br>\</div> |
| Deque axe core             |                                                                                                                                                                                                                                                           |
| OWASP ZAP Zed Attack Proxy |                                                                                                                                                                                                                                                           |
| Dependency-Track           |                                                                                                                                                                                                                                                           |
| SonarQube                  |                                                                                                                                                                                                                                                           |
