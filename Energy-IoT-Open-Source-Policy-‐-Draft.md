## Source Code Repositories
Use the public GitHub organization  https://github.com/energy-iot/  to manage top-level repositories for this project.

Use repositories for each runtime dependency open source code.  Prefix runtime-only with docker-<oss-fork>
 * [Docker-openems](https://github.com/energy-iot/docker-openems)
* Docs
* TBD add all dependencies

Use separate repositories for source code forks

Use separate repositories for net new source code

Energy IoT Open Source requires signed contributions

We will use Developer Certificate of Origin ([DCO](https://developercertificate.org/)).

Contributors should use the git commit -s option, each commit will have a message embedded such as:
**Signed-off-by: Some Developer <[some-developer@example.com](mailto:some-developer@example.com)>**
**Enable DCO enforcement on Github repos**

## Procedures for Open Source Licenses
* Follow the dependency license for any fork contributions
* For net new code, use Apache 2.0 
* Add GitHub Action to select Apache 2.0 for each new repo in the energyiot org unless it is a fork of an existing OSS project.
* We will use Apache 2.0 license when using docker/binaries from non Apache 2.0 OSS to create new turn-key deployments.

## Training 
* Certify each contributor on Linux Open Foundation Beginner's Guide to OSS LFD102 and publish the certificate under docs/oss-training-certificates
* Developers - at minimum continue taking Linux Foundation Courses as needed.
* Security - at minimum continue taking Linux Foundation Courses as needed.  The following course is recommended:[ Securing Projects with OpenSSF Scorecard (LFEL1006)](https://trainingportal.linuxfoundation.org/courses/securing-projects-with-openssf-scorecard-lfel1006)

## Community participation and outreach
* Contribution Monitor - [Aidan Barnes](mailto:aidan@axmsoftware.com), [Bello Afeez](mailto:bello.afeez@axmsoftware.com). Each monitor acts as an admin for one or more repositories in the Github energy-iot organization.
* Outbound Marketing & Communications - [Arila Barnes](mailto:aa@axmsoftware.com), [Mia Maksumova](mailto:mia@axmsoftware.com).  Leverage Github Wiki/Project and AXM Software and Energy IoT websites
* Procurement - handled by the Program Office
* Legal - handled by the Program Office

## Mentorship and Monitoring
**Keep discussions in the open.** 
* Make sure reviews and rejections are based on issues and have clear explanations.
* Avoid abusive, even toxic tones in discussions, even between senior members who know each other well and may not take offense, possibly due to cultural factors.
* If you are a maintainer,  don’t just exert control over submissions because you can.   Lead by explaining the logic of decisions, by suggesting what would be a more acceptable change set, and encouraging others to contribute their views
* One should not respond in kind and accelerate the conflict. Within a given project there is probably an explicit code of conduct and senior maintainers, which set the framework for dealing with such uncomfortable matters.

## OSS Code Contributions

1. Why does this project exist and why was it started?
This project was started as an effort to broaden the adoption of OpenEMS and democratize energy infrastructure for microgrid applications. The project exists and is committed to pioneering the development of cutting-edge Energy IoT solutions whereby it is designed to empower people across diverse sectors, including both the public and private domains and 3rd world countries. The primary goal is to not merely adapt to the ever-changing technology landscape but to actively shape it and provide viable energy solutions for everyone around the globe.
2. Does it have a collective or singular governance structure? 
Energy IoT Open Source non-profit governs contributions to this project. Thus the governing body is made up of the non-profit board members acting as a decision body.
3. What does working code mean?
Based on  [best practices ](https://bestpractices.cd.foundation/learn/overview/)identified by the Continuous Delivery Foundation:
Your code should be locally tested before submitting a pull request.  
Make a best effort to address any critical and high vulnerabilities prior to submitting a pull request.
Credit dependency projects and track versions used.
Document your work so fellow volunteers and developers can use it effectively.
All unit tests and deployments should be automated via GitHub actions and Infrastructure as Code (i.e. Terraform)
Generate a Software BIll of Material see https://github.com/david-a-wheeler/spdx-tutorial?tab=readme-ov-file

## Maintainers Work Flows and Methods
**Process and timelines for PR reviews**: for new code, use Gerrit strategy and follow forked repo workflows for dependencies contributions.

## Gerrit
Gerrit is built completely on Git, but it adds another layer of code review before changes are committed to the authoritative master repository. This review is likely to be done by multiple contributors rather than just one powerful maintainer.
While such a workflow is not exactly new (most projects have multiple reviewers with some structure for who makes the ultimate decisions) the Gerrit architecture is designed to formalize this procedure. 
This works best when there is one change per commit, rather than a block of them, as it makes it easier to review and modify/reject/accept each one on its own merits. 
To learn more about Gerrit read its[ Documentation](https://gerrit-review.googlesource.com/Documentation/).

  
**Gerrit Review Process**
From the preceding diagram, you can see that Gerrit introduces a reviewing layer that lies between the contributors and the upstream repository.
* Contributors submit their work (one change per submission is best) to the reviewing layer.
* Contributors pull the latest upstream changes from the upstream layer.
* Reviewers are the ones who submit work to the upstream layer.

The reviewers evaluate pending changes and discuss them. According to project governing procedures they can grant approval and submit upstream, or they can reject or request modifications. 

Gerrit also records comments about each pending request and preserves them in a record which can be consulted at any time to provide documentation about why and how modifications were made.

Walk through the example at[ https://gerrit-review.googlesource.com/Documentation/intro-gerrit-walkthrough](https://gerrit-review.googlesource.com/Documentation/intro-gerrit-walkthrough).
HTML which demonstrates step-by-step how to:
* Making a change
* Creating the review
* Reviewing the change
* Reworking the change
* Verifying the change
* Submitting the change.

**Continuous Integration = CI + CDelivery + CDeployment**
> How we build the code, test the code, deploy via Terraform, and run on AWS.
Please use a feature branch for any new work.
GitHub Actions are leveraged to validate code on each pull request prior to merging.
In addition, all docker containers published for AWS ECR will be periodically scanned for vulnerabilities as well. See also https://github.com/opensbom-generator/spdx-sbom-generator.