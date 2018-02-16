# How to Use CDP

 

/\*\*/ 1. Discovering the microService Contexts 1.1 - Check Catalog for
Duplicates 1.2 - Setup Repository 1.3 - Identify Bounded Contexts 1.4 -
Adhere to Standards for Naming and API Design AT&T Taxonomy (One ATT)
API Standards MicroServices Standards and Patterns 1.5 - Complete And
Upload mS Questionnaire 1.6 - Create mS Catalog Entries 1.7 - Review
Cross-Tower mS Questionnaire 1.8 - Receive Approvals 2. Designing
microServices 2.1.  Must be approved by  Northbound Governance if
exposed to developers outside of AT&T. 2.2.  Must be in  API360   prior
to deployment. 2.2.1. Must provide a full image of the SoR data to other
contexts (e.g., analytics, microServices that cache the data) using
methods specified by the Data Movement Policy as required by projects.
2.2.2. Must provide incremental changes of the SoR data to other
contexts (e.g., analytics, microServices that cache the data) using
methods specified by the Data Movement Policy as required by projects
2.3.  Must comply with the TSS Data Inventory Policy 2.3.1 Microservices
having persistent data must comply with the TSS Metadata Enrichment
Policy . 2.4.  Must use the AT&T microService Test Automation Framework
. 3. Choosing a Starter Technology 3.1 - Choosing a Starter Technology
Optimize for Your Hardest Problem Be Aware of Industry Trends Don't
Blindly Copy Others' Choices Keep Your Options Open Consider the
Developers What are your Non-Functional Requirements? Know the Long-Term
Costs Availability of Open Source Solutions Open Source Licensing Seek
Input 4. Generating an Initial Project 5. - Determining a Branching
Strategy for Delivery Branching Versioning Tagging Additional Resources
6. - Creating or Applying a Delivery Workflow 7. Determine Data Storage
Needs 7.1 - Request Capacity Needs 8. Coding Your Service Coding
REST-based Services   Standards Documentation Coding Asynchronous
Event-Based Services Events Topics DMaaP Coding Batch/Scheduling Based
Services   Patterns Pattern 8A Pattern 8B Authentication Integration -
Camunda and AJSC CADI Filter AAF Filter Testing Authentication
Integration - ANSC Disable CSP and use Basic Auth How to Use Basic Auth
With JWT Token Authorization Integration - AJSC AAFUserRoles.properties
Examples Authorization Integration - ANSC Setting up permissions on AAF
Example Authorization Integration - Camunda Prerequisites:  Steps to
enable Camunda Authorization: Testing Local Testing  KubernetesTesting
Note: Example Yaml File Implementing Monitoring Hooks Prometheus
Integration Integration with ANSC Kubernetes integration  Generated ANSC
service includes the following configuration in the deployment file.
Verify exported metric labels on Prometheus dashboard in the cluster
Grafana Logging Standard Events Making Configuration Portable and
Localizable - AJSC and Camunda Prerequisite Generated microService
Project Structure \_configrole Structure \_playbook Structure Deployment
& Verification References Making Configuration Portable and Localizable
- ANSC Prerequisite Generated microService Project Structure
\_configrole Structure \_playbook Structure Deployment & Verification
References Bad Practices  9. Implementing Test Cases Unit Test Cases
Contract Test Cases Functional Test Cases UI Test Cases  GUI testing can
be done three ways: Steps to Enable or write UI Test Cases Resources Bad
Practices Write for Supportability Dependencies Between Test Cases
Reliance on Order of Execution Not Testing the Desired Functionality
Duplicate Testing Non-portable Tests Ignoring Exceptions Excessive Setup
Dependencies on External Resources Excessive Logging Testing Irrelevant
Functionality Testing More than One Function Testing Only Positive
Outcomes Not Testing Boundary Conditions Combining Positive and Negative
Test Cases Insufficient Information in the Event of a Test Failure
Reliance on Manual Processes or Setup Not Correctly Resetting State
Between Tests Not Using Code Coverage to Verify Test Coverage Complexity
10. Pipeline Execution 11. Exposing Endpoints for Clients and Users 12.
Creating Environment and Location Specific Configurations 13.
Troubleshooting

## 1. Discovering the microService Contexts

In order to propose a new microService, you must perform the following
steps:

1.  Ensure that no other microService already exists that will meet your
    needs, or that can be extended to meet your needs.
2.  Setup repository for the Domain Model
3.  Perform Domain-Driven Design analysis to the point where you can
    identify the bounded contexts, and be able to justify your
    microService(s)
4.  Adhere to Standards for Naming and API Design

5.  Complete the MicroService Questionnaire for each microService.
6.  Create MicroService Catalog entries ("Proposed" status)
7.  Create and review the Cross-Tower MicroService Questionnaire
8.  Receive approval to proceed

### 1.1 - Check Catalog for Duplicates

All microServices (mS) are registered in a central catalog, no matter
what their current state (proposed, in-development, deployed, etc).  The
catalog contains a great deal of information about each microService and
provides access to the documentation about each microService. 

<span class="underline">**Before you propose a new mS**</span> , you
must check the catalog to make sure that...

...there is not already a mS that does essentially the same thing your
proposal does, and

...there is not already a mS that could be easily extended to
accommodate your needs

To check the mS catalog, proceed to the   [Catalog wiki page and access
the appropriate
catalog](https://wiki.web.att.com/display/cdp/mS+Delivery%3A+MicroService+Catalog)
[.](https://wiki.web.att.com/display/cdp/mS+Delivery%3A+MicroService+Catalog)

### 1.2 - Setup Repository

The domain model for the microService(s) should be retained and used
over the life of the microService(s) just as if it was part of the
source code.  The domain model created using Domain-Driven Design is a
living model that will be initially created to identify the bounded
contexts, then refined over the course of the microServices lifetimes. 
The domain model is, for all practical purposes, another "source"
artifact that needs to be managed as part of the domain. See
[Domain-Driven
Design](https://wiki.web.att.com/display/cdp/Domain-Driven+Design) for
more information as to what the model entails.

Since CDP requires the use of Git repositories for all source code that
it builds and manages as part of the microService(s), one possible
solution would be to create a CodeCloud project and repository for your
domain model.  The model should be protected and recoverable in the
event of a failure.  The actual storage of the domain model needs to
protect your investment in the domain model.  This can be accomplished
using Git or tSpace.

In either case, you will need to decide where and how you want to store,
manage, and disseminate model information.  Most modeling tools provide
the ability to create reports or extracts from the model for
dissemination to external parties that do not have the modeling tool. 
Enterprise Architect (by Sparx Systems, Ltd) also has the ability to
export the model as a "web site" that can be "zipped" and distributed to
members of the team.  The web archive allows the user to navigate the
model in much the same way as using the tool, except that it is
read-only.

If you already have a CodeCloud project, CDP can use that project and
create repositories in it for each microService.  You can also create a
repository in that project for the domain model and all DDD artifacts if
so desired.  If you do not have a CodeCloud project and you want to set
up one now for the DDD modeling effort, then see the page "[Using Git
With
MicroServices](https://wiki.web.att.com/display/cdp/Getting+Started%3A+Using+Git+With+MicroServices)". 

If you have your CodeCloud project (or you have created one) and you
wish to setup a repository for the domain model, you can manually create
the Git repository through the Arcade On Demand (AOD) dashboard.  If you
are using a modeling tool such as Enterprise Architect, it may support
Git directly and have the ability to push and pull the model
automatically.  However, if you are using a tool that does not support
Git, or you are sing a manual organization of design materials, you will
need to configure a Git client on your workstation so that you can push
and pull design artifacts yourself.  See "[Using Git With
MicroServices](https://wiki.web.att.com/display/cdp/Getting+Started%3A+Using+Git+With+MicroServices)"
for information on setting up a Git client on your workstation.

### 1.3 - Identify Bounded Contexts

Perform enough Domain-Driven Design to identify the likely bounded
contexts and high-level operations that will be required.  This will
identify the needed microServices and provide enough insight into the
domain to be able to proceed.  There are a lot of resources available to
you to help perform the [Domain-Driven Design
process](https://wiki.web.att.com/display/cdp/Domain-Driven+Design). 
This does not mean you need, or even want to, create the complete design
at this point.  You just need enough to be able to identify the bounded
contexts that you are going to propose.  That does not mean that you may
find other bounded contexts later (if you do, they will need to be
proposed and approved using this same process).  It also does not mean
that you cant change a proposed microService later by adding more
operations, or changing some of the proposed operations.  If you do, you
will need to update the microService catalog to reflect those changes.

### 1.4 - Adhere to Standards for Naming and API Design

#### AT&T Taxonomy (One ATT)

A "taxonomy" is a systematic classification of the business into
discrete functional areas.  The One ATT Taxonomy is defined by the TAM. 
This classification assigns every business activity to some place in the
hierarchy.

All microServices must be named using a namespace that is defined by the
TAM.

 Every classification in the hierarchy has a long name, a short name,
and a taxonomy ID (numeric).  For example, look at the fragment of the
TAM below:

 

The root level categories are aligned to the left, and can be opened to
show the entire classification under that category.  If we expand the
"**Sales & Marketing**" category, we see numerous lower levels of
classification.  For example,

**Solution Design** is part of **Solution Management** which is part of
**Sales & Marketing**.  Every level in the hierarchy has a long name
(descriptive name) and a short name.  The short name is shown in
parenthesis.  The taxonomy id for "**Solution Design**" is 20.04.01.01.

When creating a microService for a business domain, the microService
MUST be named with a namespace that is comprised from the taxonomy short
names.  For example, a microService that provides functionality for
"**Solution Design**" would have a namespace of
"**com.att.salesmarketing.soma.sode**". 

The official [TAM classifications are maintained on the MOTS
site.](http://ebiz.sbc.com/mots/tam_directory.cfm)

A [Job Aid has been created to help explain how to use the
TAM](https://wiki.web.att.com/pages/viewpage.action?spaceKey=AAAFD&title=Microservice+%28mS%29+FQDN+Job+Aid+for+mS+name+and+TAM+classifications)
when naming your microServices.

#### API Standards

The API exposed by all microServices must conform to the AT&T
standards.  If your microService uses a REST*ful* API, then the [RESTful
Web Services
Standards](http://tss.att.com/tssr/ppsDocument.cfm?ppsid=398) apply.  If
they are SOAP-based, then the [SOAP Web Services
Standards](http://tss.att.com/tssr/ppsDocument.cfm?ppsid=292) apply.  In
all cases, the [API Platform
Standards](http://tss.att.com/tssr/ppsDocument.cfm?ppsid=428) apply.

-   -   [RESTful Web Services
        Standards](http://tss.att.com/tssr/ppsDocument.cfm?ppsid=398)
    -   [SOAP Web Services
        Standards](http://tss.att.com/tssr/ppsDocument.cfm?ppsid=292)
    -   [API Platform
        Standards](http://tss.att.com/tssr/ppsDocument.cfm?ppsid=428)

 

#### MicroServices Standards and Patterns

All microservices must conform  to the AT&T standards for their design
and construction.  These standards also include standardized patterns
that can be utilized to solve common problems. 

-   -   [Microservice
        Standards](http://tss.att.com/tssr/ppsDocument.cfm?ppsid=479)

### 1.5 - Complete And Upload mS Questionnaire

Complete the mS Questionnaire to document the intended purpose of your
microServices, the domain they operate within, and the major operations
that they will expose.  In order to complete this questionnaire, it is
very helpful to have performed some of the Domain-Driven Design
process.  [The questionnaire is called the "MicroServices Maturity
Model"](https://tspace.web.att.com/files/app/file/486d2c56-542c-4a6c-9f7e-9311593abfc9)and
is used to gauge your level of maturity in your microService design and
intended implementation.

After you have completed the maturity model assessment, you will need to
upload it to tSpace and use that location in your catalog entries.  The
maturity model assessment must be linked to the catalog entries for the
review process.  See the page "[Uploading and Linking mS Maturity
Score](https://wiki.web.att.com/display/microservices/Uploading+and+Linking+mS+Maturity+Scores)"
for more information and how to perform this step.

### 1.6 - Create mS Catalog Entries

The microService Catalog is documented in its own wiki site.  Within
that site, there are several pages that may be of interest.  [See this
page for information on the microService catalog, how to create entries,
and what the entries must
contain.](https://wiki.web.att.com/display/cdp/mS+Delivery%3A+MicroService+Catalog)

### 1.7 - Review Cross-Tower mS Questionnaire

The cross-tower microService questionnaire form is a document that must
be filled out and submitted when the review is scheduled.  [The form is
available on the cross-tower tSpace
site.](https://tspace.web.att.com/communities/service/html/communityview?communityUuid=3d589071-d622-4a5a-992c-21ec5890939f#fullpageWidgetId=Wd2fea3d29338_419e_9e96_6fa066d86d50&folder=ae55dc3f-4f36-44d1-a008-179e8ea3e06e) 
The cross-tower CIO review team should be contacted to schedule the
reciew and to assist you in completing and uploading the document.

### 1.8 - Receive Approvals

When the mS questionnaire is reviewed by the cross-tower team, they will
be looking for several things.  This includes sufficient evidence that
you understand your domain, that the microServices that you are
proposing are actually needed and will provide benefits to the
organization, and that speed, costs, and quality will be improved.  In
particular, they are going to look for the minimum artifacts to
demonstrate this level of understanding. 

When you receive approval to proceed, you will continue to complete the
domain-driven design, proceeding to detailed design, and start the
project.  At this point, you will need to start finalizing the design
and getting a much better feel for the capacity and demand for the
microService.  This is input to the next step.

 

------------------------------------------------------------------------

## 2. Designing microServices

Placeholder for additional governance requirements placed on design. 
Need to work these in to the documentation...

#### 2.1.  **Must be approved by**  **<span class="underline">[Northbound Governance](http://tss.att.com/tssr/ppsDocument.cfm?ppsid=406)</span>** **<span class="underline"></span>** **if exposed to developers outside of AT&T**.

#### 2.2.  **Must be in ** **[API360](https://wiki.web.att.com/display/CSTest/API360)** **<sup> </sup>** **prior to deployment.**

##### 2.2.1. **Must provide a full image of the SoR data to other contexts (e.g., analytics, microServices that cache the data) using methods specified by the** **<span class="underline">[Data Movement Policy](http://tss.att.com/document/P153160.pdf)</span>** **as required by projects.**

##### 2.2.2. **Must provide incremental changes of the SoR data to other contexts (e.g., analytics, microServices that cache the data) using methods specified by the** **<span class="underline">[Data Movement Policy](http://tss.att.com/document/P153160.pdf)</span>** **as required by projects**

#### 2.3.  **Must comply with the** **<span class="underline">[TSS Data Inventory Policy](http://tss.att.com/tssr/ppsDocument.cfm?ppsid=476)</span>**

##### **2.3.1**  **Microservices having persistent data must comply with the** **<span class="underline">[TSS Metadata Enrichment Policy](http://tss.att.com/document/P172220.pdf)</span>** **<span class="underline">.</span>**

#### 2.4.  **Must use the AT&T** [**microService Test Automation Framework**](https://wiki.web.att.com/display/msTAF/microService+Test+Automation+Framework) **.**

 

------------------------------------------------------------------------

## 3. Choosing a Starter Technology

### 3.1 - Choosing a Starter Technology

Before you start, you need to understand what you’re building and why. 
Then you can choose from a selection of best-fit technologies from the
CDP Eco Template Catalog.  Look for all of the templates (seeds) on the
[Use CDP page, under the "ECO Seeds"
column](https://wiki.web.att.com/display/cdp/Use+CDP).

 

When selecting technology to use for your microService, consider a few
factors.  You often run into multiple good choices instead of one “best”
one, and any tech you pick could have deficiencies that you’ll have to
manage. So you’ll want to choose a manageable and long-term usable
technology that meets the most important goals.        .

#### Optimize for Your Hardest Problem

Identify your hardest problem(s), and only consider solutions that can
solve them.  Using a technology that can’t help solve the hardest
problem wouldn’t make sense.

The hardest problems for applications vary based on what they need to
do, how they’re used, and the functional and non-functional requirements
placed on them. Requirements could include performance, capacity,
usability, availability of knowledgeable developers, adoption,
open-source contributions, and more.

#### Be Aware of Industry Trends

Industry trends are important because they showcase new developments,
ideas, and approaches. They should be understood and adapted to the
needs of AT&T.  Not all are sustainable; don’t accept a new
trend/technology on face value without the required analysis of how it
applies to AT&T.  However, non-sustainable or short-lived trends may
still provide valuable insight into ways to improve our processes and
the technologies we use.

#### Don't Blindly Copy Others' Choices

No two software products are exactly alike. They always have differences
in requirements, deployments, operational environments, user and
developer communities, and more.  Don’t risk using someone else’s
technology choice without research and analysis of what you need first. 
Just because XYZ worked for Joe doesn’t mean it will work for you.  More
importantly, it could make you overlook selections that would work
better.  Without doing the analysis, you would not know.

#### Keep Your Options Open

Be agile when selecting technologies, especially early in product
development.  Instead of focusing on one technology, choose a few
candidates.  Experiment with and prototype the project’s most difficult
or risky areas and learn which technologies will work best.  Even after
you decide, avoid getting so locked into that technology that you can’t
change.  Unforeseen situations like new requirements, business demands,
and market shifts may force you to.  Making it as easy on yourself as
possible will make the changes easier and cheaper.

#### Consider the Developers

No matter what you choose, the product must be developed, tested,
packaged, deployed, and supported.  Consider the resources that you have
that can do these tasks.  Choosing a cool new tech may make you happy,
but if we can’t get developers to build it at a reasonable cost and
speed, then it’s not a good strategic choice for the company. 

#### What are your Non-Functional Requirements?

Keep non-functional requirements in mind, especially strict performance
and scalability requirements.  They may dictate specific design
approaches like stateless and idempotent services, and can place higher
demands on back-end technologies like data stores and caching.  These
cascading requirements create dependencies between the application’s
different parts, and may require different design approaches and
different technology selection.

#### Know the Long-Term Costs

Nothing is free!  Even open-source software has costs associated with
it.  So does project management, development, testing, packaging,
deployment, monitoring and support.  Identify what each of these needs
for each selected technology, and find the total cost (initially as well
as recurring).  Choose technologies that can lower costs while improving
these processes.

#### Availability of Open Source Solutions

Despite how much open-source exists and how incredibly fast it’s
growing, few of these products will get widespread adoption and support
from the community.  Someone might publish the best widget ever
conceived, but it should be viewed carefully if it can’t get community
backing.  Open-source comes with the benefit of wide community support
of a product that helps us in the long term.  So if you choose an
open-source product with a small or inactive community, you take on the
risk of supporting and extending that code, thus increasing cost and
risk.  In general, we should avoid this.  You can usually find
alternatives with much better support that will help mitigate risks and
lower costs.

#### Open Source Licensing

Be very careful selecting open-source products for your project.  Not
all of their licenses are equal!  Beware of licenses that require you to
publish your source code when you include the library.  In general, you
should not use licenses like the GPL.  The LGPL (Lesser Gnu Public
License) doesn’t require you to disclose your source code and lets you
include the library in your product if you don’t modify the code or
derive works from it.  However, every license must be inspected and if
in doubt, get help from AT&T legal in choosing the correct licenses. 

#### Seek Input

Don’t do it alone.  Talk to people who have experience with a wide set
of technologies.  Widen your view; don’t focus on one specific
technology early on.  The old saying, “If you’re a hammer, everything
looks like a nail,” applies in this case.  If you go into analysis with
a preconceived bias towards a tech or approach, that’s all you’ll see. 
Widen your view initially so you get the best possible set of choices. 
Seek assistance from others who have experience with multiple
technologies and projects.  Experience is the best teacher.

------------------------------------------------------------------------

## 4. Generating an Initial Project

Once you’ve selected technologies, start work by generating at least one
project into a Git repository that you provided [during onboarding to
the
platform](https://wiki.web.att.com/display/cdp/Getting+Started+With+CDP).
The generation function will create the necessary Jenkins jobs, as well
as build, deploy, and test automation stubs to fully automate delivering
your project to production.

------------------------------------------------------------------------

## 5. - Determining a Branching Strategy for Delivery

Before you start full development, make sure you have a branch
management strategy for delivering your code.  Questions you must
address include:

1.  1.  How will multiple developers co-develop?
    2.  How will multiple versions co-exist in testing and production
        environments?
    3.  How frequently do I anticipate code moving through the
        lifecycle? (hint: faster is better).
    4.  How will features and bugs move to a build flow and how will
        build flows become release candidates that can deploy to
        production
    5.  How will the source code strategy support canary deployments

### Branching

Use the ‘master’ branch for in-progress release enhancements.  For an
additional layer, you could use the Gitflow model with a 'develop'
branch for in-progress release enhancements.  The 'develop' branch
contents would then merge into 'master' when ready to create a release
candidate with the potential to deploy to production.

For each enhancement/user story, create a feature branch from ‘master’
(or from 'develop' or appropriate release branch if enhancing an already
deployed version).  Make the feature branch name
meaningful/self-descriptive or include the story number.

Release branch name format = release/vX.Y (i.e. release/v1.0)

For production bug fixes, create a bugfix branch from the appropriate
release branch.  If it doesn’t already exist, create the release branch
from the appropriate Tag of the deployed version you want to fix.

When you complete, successfully unit test, and commit code enhancements
to the feature or bugfix branch, create a pull request for review
approval from at least one other team member (2+ is suggested).  When
approved by at least one person (preferably though all approvers), merge
the changes back to the corresponding master or release branch.  If
merging back to a release branch, the developer must evaluate them. 
They should determine if the code changes should merge back into master
as is, an alternate version of the changes, or not at all, depending on
the differing states of the impacted code versions.  Bottom line, make
sure any bug fixes are also represented in master so the defect doesn't
return in future releases.

When enhancing a release branch, ensure that you increment the patch
version higher than the deployed version, either manually or
automatically via the deployment process.

It's strongly encouraged to perform frequent bite-sized commits to the
local repository (perhaps with each successful round of code & unit
testing), with occasional-to-frequent pushes to the remote repository.

### Versioning

POM Version Format = X.Y.Z-SNAPSHOT (X Major, Y Minor, Z Patch)

At the start of a release development cycle (i.e. per sprint, every
other sprint, etc.), set the application pom version (or appropriate
version file if not Maven) to the appropriate version.  Ensure the major
or minor version was incremented since the last production deployment
version (unless already working from an existing release branch).  This
allows for branching from a tag in the future in order to make
production fixes/updates in parallel with an in-progress enhancement
release development effort in ‘master’ branch.

Increment major version if major/significant enhancements are planned
(i.e. incompatible API changes

Increment minor version if planned enhancements are not significant
(i.e. backwards compatible changes)

Increment patch version if performing bug fixes (i.e. backwards
compatible bug fixes)

Refer to **[Semantic Versioning](https://semver.org/)** for additional
versioning direction.

### Tagging

Create a Tag when building a package for deployment.

Use a meaningful and unique tag name format.  Use values that allow you
to trace back to the source and process you used to create the tag.

Tag Name Format = &lt;service&gt;-&lt;POM version&gt;-&lt;uniqueId…&gt;
(i.e. inventoryms-1.0.15-12345678)

### Additional Resources

-   -   [How to configure branch in
        ECO](https://wiki.web.att.com/display/cdp/How+to+configure+branch+in+ECO)
    -   [Gitflow
        Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
    -   [Comparison of the Gitflow and Github tagging and branching
        processes](https://lucamezzalira.com/2014/03/10/git-flow-vs-github-flow/)

------------------------------------------------------------------------

## 6. - Creating or Applying a Delivery Workflow

Once you’ve established a branching strategy, you’ll need to select and
configure a workflow that implements it.  This may be a one-time
activity from which you build and deploy many services, or you may
choose to have different workflows for different services categories.

Follow [mS Technical Collaboration
Overview](https://wiki.web.att.com/display/AAAFD/mS+Technical+Collaboration+Overview)

For a Pipeline:

-   The sponsor of any configured MechID that will deploy to production
    should NOT contribute directly to the deployed artifact (i.e. a
    developer responsible for the application’s code should not sponsor
    the MechID used to deploy to production.  An operations or
    management supervisor would be better.)
-   Ensure the MechID sponsor is an admin of the Eco Teamspace. This
    allows the corresponding IT Services and AAF passwords to update.
-   A configured Pipeline Flow that deploys to production should consist
    of the deployment steps to each phase/environment used before it
    (i.e. Dev/Test/Perf/Prod, Dev/Test/Prod, etc.).
-   A separate Pipeline Flow should NOT be created for each environment
    (i.e. test only, prod only, etc.)
-   Versions should be properly managed according to [Build Versioning
    and Pipeline Instance
    Relationship](https://wiki.web.att.com/display/cdp/mS+Delivery%3A+Deployment)
    and [Determining a Branching Strategy for
    Delivery](https://wiki.web.att.com/display/cdp/mS+Delivery%3A+Planning)
-   Properly assign deployment approval responsibilities [CPFCOMM-333:
    Deployment
    Approvals](https://wiki.web.att.com/display/cdp/CPFCOMM-333%3A+Deployment+Approvals)

CDP Deployment:

-   Complete assessments of [Pre-Production
    Checklist](https://wiki.web.att.com/display/cdp/Pre-Production+Checklist)

Deployment Update Info

-   Kubernetes tutorial on [Performing Rolling
    Updates](https://kubernetes.io/docs/tutorials/kubernetes-basics/update-intro/)
-   Kubernetes [Canary
    Deployments](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/#canary-deployments)
-   AJSC POC for [BlueGreen
    Deployment](https://wiki.web.att.com/display/ajsc/BlueGreen+Deployment)

------------------------------------------------------------------------

## 7. Determine Data Storage Needs

Most services will have some sort of database and data storage needs.   
Before you code your service, you’ll likely need to evaluate and choose
the types and technologies you need.  

**Database Types and Provisioning** - CPFCOMM-314 - Create Wiki Content
- Database Types and Provisioning Backlog

**Flat Storage Types and Provisioning -** CPFCOMM-315 - Create Wiki
Content - Flat Storage Types and Provisioning Backlog

**Bad Practices -** CPFCOMM-351 - Create Wiki Content - Data Storage Bad
Practices Backlog

 

### 7.1 - Request Capacity Needs

Evaluate the demand and projected capacity that the microService will
require.  You’ll need this to request the right amount of resources from
the runtime environment(s) that will host it. You can request the
capacity through the [Support for CDP
page](https://wiki.web.att.com/display/cdp/Support+for+CDP).

 

------------------------------------------------------------------------

## 8. Coding Your Service

Now that you've worked out your workflow, your delivery and storage
technologies, and how you'll branch management and versioning, you can
build a service! You're likely to build three general types of service:

1.  1.  REST-based Services - services that expose HTTP/REST endpoints,
        typically with a JSON workload, for use as app-to-app APIs or as
        a destination for a modern HTML5 user interface.
    2.  Asynchronous Event-Based Services - services that react to event
        received asynchronously, generally over a queue or topic-based
        broker like Apache Kafka.
    3.  Batch/Scheduling Based Services - services that perform some
        action based on a pre-determined schedule.  These typically
        perform some type of bulk operation like moving data to an
        external system, doing some form of daily data reconcilation,
        etc.

### Coding REST-based Services  

This section defines the expected development practices for creating and
supporting RESTful services.  Different technologies (Java, Python,
Node.js, etc) may have different implementations of the same concepts,
but the concepts are critical.  In some cases, AT&T may have established
standards for specific technologies (such as Java).  This page does not
explain REpresentational State Transfer (REST), or how to code
interfaces in specific technologies; Rather, it explains the required
implementation to satisfy machine-generated documentation, usability,
security, enhancements, and support for the services.

### Standards

AT&T has established several standards that you must follow when
building and deploying microServices. 

The standards that apply to a service’s API include:

-   -   -   Implement all java REST*ful* microService APIs using the
            [JAX-RS V2 standard,
            JSR-339](https://jcp.org/en/jsr/detail?id=339).
        -   All REST*ful* microService APIs, regardless of technology,
            must follow the[AT&T TSS standard: REST*ful* Web Service
            Standard](http://tss.att.com/document/R113140.pdf)
        -   All REST*ful* microService APIs, regardless of technology,
            must adhere to the [Microsoft REST*ful* API
            Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md)

### Documentation

Use the “machine-generated documentation” approach to generate
documentation on how to use various services and the operations they
expose.  We don’t rely on manually-maintained documentation because it’s
difficult and expensive to maintain, and not as reliable as the code
itself. 

Machine-generated documentation can easily determine a lot from the
code.   
It can identify the:

-   -   -   method/operation names
        -   return values
        -   argument types and order
        -   exceptions thrown
        -   data structures used for arguments and return types
        -   structure of the service itself.

However, machine-generated documentation cannot supply many usability
details, like:

-   -   -   what happens when a specific value is specified in an
            argument?
        -   what causes the various exceptions that might come from an
            operation?
        -   what does a null for an argument mean?

We can’t get these types of details from structural analysis of the
code.  Instead, many implementation technologies allow for some form of
meta-data or markup (like java annotations) to insert into the code.  In
the case of JAX-RS, we can use annotations to supply information for
code generation as well.  Different technologies may use a similar
approach.

CDP uses the Swagger product to generate documentation from the source
code.  Swagger relies on both determining the code structure, and on
annotations or metadata inserted into the code.  Swagger can generate
documentation about the service, its operations and the data types
interchanged with them (both arguments and return values).  To assist
with generating documentation, we can insert annotations into the method
AND classes that represent the data types used as arguments and return
values.  Different technologies have similar capabilities.

 

![](attachments/730471851/730471848.png){width="1050"}

  
Swagger can utilize the existing JAX-RS annotations in a java-based
service implementation.  It can augment these annotations using its own
set to supply more information to the user.   
It also supports "indirect" arguments, like those you might find in a
framework that packages the original arguments together into a
containing object (such as Apache Camel).   
The example above shows the use of the "ApiImplicitParams" annotation to
handle this case.  If using JAX-RS natively, use the ApiParam annotation
instead.

![](attachments/730471851/730471849.png){width="1050"}

### Coding Asynchronous Event-Based Services

Eventual consistency and loose coupling in Domain-Driven Design apply
through separate, asynchronous events.  Produced and consumed by
microServices (or other application components), these events convey
meaning about outcomes or conditions that might trigger more processing
in other services.  They break the synchronous coupling between the
action’s initiator that generated the event, and the event’s consumers
downstream.  Isolated from the originator, the consumers operate on
different timelines.

When using event-based processing, it’s important to isolate the event
producers from the event consumers.  If the producers needed to know
where to send events any change, extensions, or additional consumers to
the interaction would require extensive code changes.  This would result
in a many-to-many connectivity problem where all producers and consumers
know each other, and it does not scale!

 

So, in order to gain isolation, they use an intermediate “broker.” All
producers and consumers know this software component, but they don’t
know each other.  Instead, a producer creates an event and presents it
to the broker, then the broker distributes it to all interested
consumers.  The broker manages the acceptance, persistence, and delivery
of events to all services that want to receive them.     

This type of interchange has a formal messaging model called
“Publish-Subscribe” (also called pub/sub).  The broker that manages it
is called a “Topic.”  A service registers its interest in receiving
events by “subscribing” to a topic.  All events published to that topic
are sent to its subscribers.  A publisher can publish events into
multiple topics, and a subscriber can subscribe to multiple topics.

All events presented to a specific topic are delivered to all of its
subscribers.  If they need different event “streams” (different types of
events to different subscribers), then they can use multiple topics.

Say for example you want to send notifications of orders placed and
customers billed.  Not all subscribers would want both types of events,
so you would create separate topics, segregating events by “type.”  Any
subscribers who want to know when someone was billed would subscribe to
the billing topic, and those interested in when a shipment sent would
subscribe to the shipping topic.  Put simply, a publisher can publish
into more than one topic, and a subscriber can subscribe to more than
one topic; so you use different topics to segregate different types of
events.

[](https://wiki.web.att.com/display/cdp/mS+Delivery%3A+Development){.unresolved}

#### Events

The events themselves are data objects that should contain enough
information for a subscriber to process it.  For example, if an event
indicates a created payment, it should also include info about the
account, product(s), customer, amount, etc. so that the downstream
systems have enough context to understand.  We want to minimize the
amount of interaction between microServices, so it’s counterproductive
for consumers to contact the producer for information they could have
sent in the event.

#### Topics

The publisher should distribute event mechanisms through topics, not
queues (Queues use point-to-point messaging and don’t provide for
multiple consumers).  Topics allow additional consumers to subscribe to
them and receive events, allowing enhancement and extension of the
enterprise system, without requiring code changes. 

For a new service to react to new payments, it just needs to subscribe
to the topic.  This would not modify or impact the payment system in any
way.

#### DMaaP

Producers and subscribers MUST use the DMaaP (Data Movement as a
Platform) product to implement all topics and manage all event flows. 
DMaaP, a sophisticated messaging system built on top of Kafka, provides
data analysis, visibility, and control.  It supports “durable”
subscribers, meaning events won’t get lost if multiple subscribers
register with the topic and one isn’t “up” at the time.

DMaaP contains three significantly different capabilities.  The *data
router* facilitates large data set movement, like file transfers, but
isn’t useful in event processing.  The *replication router* replicates
databases and data stores.  The DMaaP *Message Router* implements the
publish/subscribe semantics needed for event processing. This feature
should be used.

 

Refer to [DMaaP](https://wiki.web.att.com/display/cdp/DMaaP)for more
information.

### Coding Batch/Scheduling Based Services  

 

Batch processing involves bulk data processing (such as large amounts of
inserts, updates, deletions, extractions, triggering time-initiated
operations, etc.).  These activities differ from the interactive
workload, mostly due to the scale of the data and operations involved. 
A batch process may often generate as much (or more) access to the data
store and processing logic than all of the day’s interactive traffic. 
Batch processes, triggered mostly by either an event or a time-of-day
alarm (like Chron), usually have restricted time windows in which to
operate.  Each domain’s batch processing requirements will vary widely.

Batch processes exist to perform several common functions:

-   -   extract data for processing elsewhere
    -   update data to synchronize with an upstream or downstream system
    -   perform data loads of new data
    -   trigger additional processing based on time
    -   perform archival and database cleanup

Batch processes often deal with diverse, homogeneous data sets.  They
can extract data from multiple different tables or processes, and direct
imported/updated data to multiple destinations as needed.  For example,
an extract from another system may need to process multiple different
transaction types, such as updates, inserts, or others that might
trigger additional processing.  And while batch processes share many
similarities, each one likely has differences in its exact nature.

When you refactor a monolithic application to microServices, many of
these functions will often move into different ones.  If processed in
the same way, the batch containing heterogeneous data would need to
interact with multiple microServices, causing interaction between
services that leads to high overhead and delays.  Instead, they should
refactor and split up the batch so that any operations the microServices
need to perform are isolated to each mS.  Using a “splitter” pre-process
that extracts different processing types from the batch (and can create
multiple homogeneous batch processes) would direct each stream to
individual microServices for processing.

 

*"Using a 'splitter' pre-process... would direct each stream to
individual microServices for processing."*  
The following figure shows how to accomplish this:

Extracts can also accomplish the reverse of this. Multiple homogeneous
extract streams can combine, creating a heterogeneous data stream for
transmittal.

Time-initiated processing can happen using batch as well.  For example,
someone could schedule a batch “job” at some time of day, and initiate
some operation on a microService to process pending data.   
The processing should move into the microService, not stay maintained in
the “job.”  The job only initiates the process.

#### Patterns

Batch processing has two different patterns: 8A and 8B.  Both strive to
move all of the batch workload processing into the microService. 
Additionally, the microService employs batch algorithms that should be
written to process large batches of data, and optimized to operate on
vectors (sets of data) and access the data store in a batch mode. Using
interactive, scalar-based approaches to batch won’t get the high
throughput required and will consume too many resources, generating
large overhead.

MicroServices that interact with additional microServices during batch
processing should be optimized to work with vector data (lists and sets)
rather than scalar (single value) requests.  This also applies to other
record systems that might perform batch processing.  In many cases,
existing batch processing simply “hits the database” directly. This
violates key mS principles when interacting between microServices and
must not be allowed.  Batch processing within the microService that owns
the data can access its own database directly, but not the databases of
other microServices or applications.

##### Pattern 8A

In this pattern, a single microService performs all of the processing of
a single batch process.  The batch initiation actually delegates the
batch processing to the microService.  If in the past, a chron “job”
executed a batch “job,” that “job” would now delegate processing to the
microService.  All of the batch job’s original processing logic is now
part of the microService.  

This pattern ingests the entire batch process into a single microService
instance and requires some of the refactoring mentioned earlier.  Also,
separate microService instances may be reserved and designated only for
batch processing, eliminating the impact that interactive traffic would
otherwise suffer if they included them

##### Pattern 8B

Pattern 8B, a more sophisticated pattern, allows for a "batch
controller" to integrate into a microService.  This batch control
function could implement scheduling, splitting, combining, and
triggering functions.  It could also provide services like chunking
where the batch could break up into blocks and distribute across
multiple replicas.  This pattern requires more effort in design and
development, but could be used for very complex batch processing
requirements.

### Authentication Integration - Camunda and AJSC

Authentication for the AJSC framework is performed using the CADI filter
(servlet filter, deployed into the web server container). The CADI
filter can be used as a standalone component if the user wishes to
perform only authentication. It is also integrated within the AAF filter
(also a servlet filter), as a pre-requisite to the authorization
process. This wiki will describe details on how authentication is
performed for your service using both the CADI and AAF filter.

-   -   -   CADI Filter
        -   AAF Filter
        -   Testing

#### CADI Filter

 To integrate the CADI filter in your AJSC app, follow the steps below.

<span class="underline">**Step 1:  
**</span>  
You need to add the following three dependencies to your project
pom.xml.

**pom.xml  
**

****Please check for the latest non-SNAPSHOT version available of these
three components at <http://mavencentral.it.att.com:8084/nexus/>.****

 

 

``` text
<dependency>
    <groupId>com.att.cadi</groupId>
    <artifactId>cadi-aaf</artifactId>
    <version>1.x.x.x</version>
</dependency>
<dependency>
    <groupId>com.att.cadi</groupId>
    <artifactId>cadi-client</artifactId>
    <version>1.x.x.x</version>
</dependency>
<dependency>
    <groupId>com.att.cadi</groupId>
    <artifactId>cadi-core</artifactId>
   <version>1.x.x.x</version>
</dependency>
```

 

 

**<span class="underline">Step 2:</span> **  
  
You need to place the cadi.properties file inside the project directory,
where it can be loaded during execution (such as a resource file). A
sample cadi.properties file is provided below.

**cadi.properties**   Expand source

Most of the properties above can be configured to your need, such as the
log level and aaf\_url depending on the aaf environment you want to
target. There are five key properties inside cadi.properties-

1.  1.  1.  cadi\_keyfile
        2.  cadi\_keystore
        3.  cadi\_keystore\_password
        4.  aaf\_id
        5.  aaf\_password

cadi\_keystore can be retrieved using the following wget command, and
should go inside the project directory, just like the cadi.properties
file.

 

 

``` text
wget:  http://aaf.dev.att.com:8096/truststore2016.jks
```

 

The aaf\_id and aaf\_password are the mechid and its encrypted password,
used to pull down the user's permissions in the namespaces of which the
mechid is an admin. The cadi\_keyfile is the key used to encrypt the
password.

To generate that key and to encrypt, you will need cadi-core jar. This
should already be available in your local maven repository at
com/att/cadi directory. Follow the commands below.

To generate the key called 'keyfile'-

 

 

``` java
java -jar <path>/cadi-core- 1 .x.x.x.jar keygen keyfile
```

 

To encrypt the password using that key-

 

 

``` java
java -jar cadi-core- 1 .x.x.x.jar digest <MechId Password> <Path of the keyfile>/keyfile
```

 

Once encrypted, put the encrypted password, with the phrase "enc:" <span
class="underline">**preceding it**</span> , as the value for
aaf\_password property. For example, if the encrypted password is
"**abcdef**", the value for aaf\_password property would be
"**enc:abcdef**". Place the keyfile inside the project directory, and
specify its location as the value for cadi\_keyfile property.

More information regarding all available configurable properties inside
cadi.properties can be found at [CADI Configuration
Options](https://wiki.web.att.com/display/cadi/Full+CADI+Configuration+Options).

**<span class="underline">Step 3:</span>**  
  
After setting up the configuration for CADI filter, you need to register
the CADI filter within your application. To do so, place the following
three methods in any class with a @Configuration annotation.  The
@Configuration annotation defines the class as a Spring configuration
class, and the methods are used to define instantiation, configuration,
and initialization logic for objects that the Spring IoC container will
manage.

Note that you need to identify the location of cadi.properties file
inside the propAccess() method above.

For more information regarding CADI filter, please visit its [official
documentation page](https://wiki.web.att.com/display/cadi).

 

 

``` java
@Bean
public PropAccess propAccess() {
     PropAccess access =  new PropAccess( new String[]{ "cadi_prop_files=<PATH>/cadi.properties" });
     //PropAccess access = new PropAccess(new String[]{"cadi_prop_files=etc/config/cadi.properties"});
     return access;
}
@Bean (name =  "cadiFilter" )
public Filter cadiFilter()  throws ServletException {
     return new CadiFilter( true ,propAccess());
}
@Bean
public FilterRegistrationBean cadiFilterRegistration()  throws ServletException {
     FilterRegistrationBean registration =  new FilterRegistrationBean();
     registration.setFilter(cadiFilter());
     registration.addUrlPatterns( "/*" );
     registration.setName( "cadiFilter" );
     registration.setOrder( 0 );
     return registration;
}
```

 

 

#### AAF Filter

As mentioned before, the AAF Filter **integrates** the CADI Filter to
perform authentication before doing authorization. Therefore, using the
AAF filter to do authentication is the same as using the CADI filter.
However, you will need to configure authorization rules when using the
AAF Filter, but not to use the CADI Filter. Look for more information
about the AAF Filter on the AJSC [wiki
page](https://wiki.web.att.com/display/ajsc/AAF+Filter).

To set up the AAF Filter for authentication, follow the steps below.

<span class="underline">**Step 1:**</span> Include the AAF Filter as
part of project, either through ECO at project creation time, or by
manually including the aaf-filter dependency in the project pom.xml.

 

Check the latest version
on [mavencentral](http://mavencentral.it.att.com:8084/nexus/#welcome).

**pom.xml**

 

``` java
<dependency>     
     <groupId>com.att.api.framework</groupId>     
     <artifactId>ajsc-aaf-filter</artifactId>     
     <version> 200 .x.x</version>
</dependency>
```

 

****<span class="underline">Step 2:</span> ****

Follow step 2 of CADI Filter setup from above.

****<span class="underline">Step 3:</span>**  **

You will need to tell the AAF filter where to find the cadi.properties
through the JVM argument with the name  **cadi.properties.location** .
For example, if you have placed cadi.properties file in directory
src/main/resources, you would pass the JVM argument as follows:

-Dcadi.properties.location=src/main/resources/cadi.properties

**<span class="underline">**Step 4:**</span> ** **Set up Authorization
rules in a property file. Instructions on setting up authorization rules
for the AAF filter can be found on the [Authorization Integration
documentation page](https://wiki.web.att.com/x/NQNvKg).**

 

#### Testing

Now the service is all set to use CADI filter/AAF Filter for
authentication.

-   -   To test through a rest client, you should pass in your aaf
        credentials (<userid@csp.att.com> and global login password) as
        Basic Auth Header. If authentication succeeds, you can access
        the requested resource. If not, the transaction will stop and
        you get a 401 error.
    -   To test through a browser, if you're set up to use CSP Global
        logon and your host domain is AT&T-specific
        ([att.com](http://att.com), [sbc.com](http://sbc.com), etc.), it
        will redirect you to global logon if you haven't already logged
        in. If you have, it will authenticate you using the CSP cookie
        stored inside your browser.

![](attachments/730471851/730472523.png){width="700"}

Still testing through the browser, if you access through a non-AT&T
specific host (such as localhost), then a pop up screen will appear
where you can enter your aaf credentials.

 

### Authentication Integration - ANSC

In **ANSC**, AAF is enabled by default.  All of the required packages
get generated along with the service.  All the required code base for
AAF is bundled as npm packages.

-   -   -   **@com.att.ajsc/enforcerjs**
        -   **@com.att.ajsc/aaf**
        -   **@com.att.ajsc/gatekeeperhapijs**

The enforcerjs package includes the gatekeeperjs and aaf packages that
do the actual authentication/authorization.

**See a flow chart of the process on the right.** (Click the image to
view full-size.)

In ANSC, AAF is enabled by default on two of the sample routes
(helloworld.js and login.js) that get generated along with the service.

 

When you scaffold your project for ANSC, you need to look for two files
that use **Basic Auth** and **CSP**.   
By default these routes come enabled to use CSP or Basic Auth

**In routes/helloworld.js**

This route uses the **enforce** method from enforcerjs package, along
with onPreAuth, one of the hapi.js lifecycle hooks.  It is called,
regardless of authentication iperformance.

**In routes/login.js**

This route uses **aafRunner** function in the post route for login,
required from

npm package **@com.att.ajsc/aaf.**

#### Disable CSP and use Basic Auth

To disable CSP, just comment out **config.ext.onPreAuth,** which uses
the **enforce** function.

Commenting this out will no longer make use of the enforce method, which
checks for the CSP cookies that set when you use global logon, and
checks if you're using a registered domain name (example
[att.com](http://att.com)).

#### **How to Use Basic Auth With JWT Token**

In ANSC, the JWT token strategy applies for basic authentication. 

To use it in **config.auth,** change '**false'** to **'token'** in
strings. This will tell hapi to use the **token** **strategy**.

In order to use this, you will either:

-   -   -   Hit the **/login** route from the browser
        -   POST to it with authorization header set in postman to Basic
            Auth and pass in your username and global logon password.

If authenticated, you'll get a token in the header that you can then
pass as authorization and value of token.

This will only apply to routes that have 'token' set in config.auth in
the routes.   
If config.auth is set to false for a given route, then that route will
have one authentication check.

If you set **'token'** for a given route and pass the **token**'s
authorization and value in the header during login, the token strategy
will verify it.   
If valid you can access the route.

### Authorization Integration - AJSC

The AAF servlet filter performs authentication for the AJSC framework
using the CADI filter.  It accesses the user’s permissions in the
namespaces for the mechid, specified in the cadi.properties.  This
mechid must be a namespace administrator to perform authorization.
Follow the steps below to set up authorization rules for your AJSC
service using the AAF Filter.

Complete documentation on the AAF filter can be found on the AJSC site,
at AAF Filter

Step 1: Perform Step 1 and Step 2 under Authentication Integration for
AJSC.

<span class="underline">**Step 2:** </span>

<span class="underline"></span> You will need to define a mapping of
URLs and permissions for AAF to check in the file
named **AAFUserRoles.properties**.

You can place the file anywhere within your project structure, but you
have to define its location as a JVM argument with the name,
“aaf.roles.properties.”

For example, if you placed the “AAFUserRoles.properties” file in etc/aaf
directory as shown to the right, you would add the following argument
in the list of JVM argumemts:

 

``` java
-Daaf.roles.properties=etc/aaf/AAFUserRoles.properties
```

 

 

![](attachments/730471851/730472531.png){height="400"}

#### AAFUserRoles.properties

The file's contents will be **one or more lines** in the format
described below:

${URL\_PATTERN}
(${METHODS})=${PERMISSION\_1},${PERMISSION\_2},...,${PERMISSION\_N}

-   -   -   URL\_PATTERN is the pattern AAF will match against the
            servlet path of the request.
            -   For example, if the request URL
                is [http://zltv9999.vci.att.com:9800/restservices/v1/service/hello](http://zltv9999.vci.att.com:9800/restservices/v1/service/hello,),
                and
            -   the base url
                is: [http://zltv9999.vci.att.com:9800](http://zltv9999.vci.att.com:9800/restservices/v1/service/hello,)
            -   the context path is: /restservices/v1
            -   the servlet path is: /service/hello, the URL\_PATTERN
                will be matched against /service/hello only.
        -   METHODS can be either
            -   ALL, or
            -   one or more of GET,PUT,POST,DELETE

Each PERMISSION is in the format described below:

{TYPE}\|{INSTANCE}\|{ACTION}

Type, instance, and action components make up an AAF permission
instance. See below for demonstration

#### Examples

 

``` java
/** (ALL)=com.att.ajsc.access|*|read
```

 

The above example means the following:

-   -   -   **/\*\* **for URL means that AAF must do the following
            authorization check(s) for all requests.
        -   Method ALL means AAF must check permissions on the right
            side of the equation for **ALL** HTTP Requests (GET, POST,
            PUT, DELETE) that match the first bullet point’s URL
            pattern.  
            -   The user must
                have **com.att.ajsc.access\|\*\|read** permission

 

``` java
/** (GET,PUT)=com.att.ajsc.access|*|read
```

 

The above example means the following:

-   -   -   **/\*\* **for URL means that AAF must do the following
            authorization check(s) for all requests.
        -   Method GET,PUT means AAF must check permissions on the right
            side of the equation for **PUT and GET **HTTP Requests that
            match the URL pattern from the first bullet point

-   -   -   -   In other words, if a PUT request comes in for any URL,
                then it does **NOT** need AAF authorization.

        -   The user must
            have **com.att.ajsc.access\|\*\|read** permission

 

``` java
/** (POST)=com.att.ajsc.access|*|read,com.att.ajsc.mariadb.access|*|read
```

 

The above example means the following:

-   -   -   **/\*\*** matches any URL, and results in the checking of
            all requests
        -   Method POST means AAF must check the permissions on the
            equation’s right side for **POST **HTTP Requests that match
            the URL pattern from the first bullet point
        -   The user must
            possess **com.att.ajsc.access\|\*\|read** and **com.att.ajsc.mariadb.access\|\*\|read **
            -   In other words, if the user possesses only one of those
                permissions, the request will be denied.

 

 

``` java
/** (ALL)=com.att.ajsc.access|*|read
/service/** (PUT)=com.att.ajsc.mariadb.access|*|read
```

 

The above example means the following:

-   -   -   **/\*\* (ALL)** as above, the URL wildcard matches all URLs
            and ALL matches any HTTP method, resulting in authorization
            check(s) for all requests and all methods
            -   The user must
                have **com.att.ajsc.access\|\*\|read** permission
        -   /service/\*\***  (PUT) **for URL means that all requests
            whose URL begins with */service/ *and whose http method is
            PUT must have the following authorization check(s).

-   -   -   -   The user must
                have **com.att.mariadb.access\|\*\|read** permission

 

 

``` java
/service/hello (ALL)=com.att.ajsc.mariadb.access|*|read
```

 

The above example means the following:

-   -   -   /service/hello**  (ALL) **for URL means that AAF must do the
            following authorization check(s) for all requests whose URL
            is exactly /service/hello, and for ALL request methods that
            match that url pattern.
            -   The user must
                have **com.att.mariadb.access\|\*\|read** permission.

### Authorization Integration - ANSC

Follow the steps below to set up authorization rules for your ANSC
service.  Look for more information about AAF on the [<span
class="underline">wiki
page</span>](https://wiki.web.att.com/display/aaf/Application+Authorization+Framework).

 

<span class="underline">**Step 1:**</span>   Perform Step 1 and Step 2
under [<span class="underline">Authentication Integration for
ANSC</span>](https://wiki.web.att.com/display/cdp/mS+Delivery%3A+Development#mSDelivery:Development-AuthenticationIntegration).

<span class="underline">**Step 2:**</span> ** **You will need to define
a mapping of URLs and permissions for AAF to check in the file
named **user.permission.js**, located in your project's **config**
folder.

#### Setting up permissions on AAF

![](attachments/730471851/730472540.png)

![](attachments/730471851/730472541.png)

If you want authorization rules set up for an app, you’ll need to create
roles

and permissions on AAF.  Follow the steps below.

1.  1.  1.  On AAF, create one or more roles to associate different
            permissions and users. (Hint: use “role create” and “role
            user add” commands.)
        2.  Create AAF permissions for your application's authorization
            rules as follows (Hint: use “perm create” command).
            1.  “Type” of permission is the value you will add to
                config/user.permissions.js file. All permissions
                associated with one app must share the same "type"
                value.
            2.  'Instance' of permission is your application's URL/API
                pattern.  

                ![](attachments/730471851/730472542.png)

            3.  “Action” of permission means the HTTP method of the
                request you’re allowing access for (GET, POST, PUT, etc)
            4.  Grant the permissions you created to one or more roles. 
                (Hint: you can do this after step 2 with “perm grant” or
                as part of \#2 by specifying roles to grant permissions
                to with “perm create.”
                1.  Associate the AAF permission types with
                    authorization endpoints by defining the “aafapp”
                    properties inside nginx.properties

You can perform steps 1-4 using cli commands on the AAF dashboard
command promp or via the AAF API.  For more info on cli commands, see
this page .  For more info on AAF API, click on the “AAF API” tab on AAF
dashboard home page.

 

 

To do the following steps, you **must** be a namespace admin.

 

Read the next section for an example of how to set permission rules on
an example application called "entrycardemo."

#### Example

To create permissions and roles for the "entrycardemo," assume a
namespace of "com.att.ajsc."   
The example will create four different permissions and associate
them with two different roles.

 

The AAF Prod UI Url is [<span
class="underline">https://aaf.it.att.com:8095</span>](https://aaf.it.att.com:8095/).

 

Assume the example application has five API endpoints:

-   -   -   /rest/&lt;servicename&gt;/v1/hello
        -   /rest/&lt;servicename&gt;/v1/user/:id
        -   /rest/&lt;sesrvicename&gt;/v1/goodbye
        -   /rest/&lt;servicename&gt;/v1/goodbye/customMessage
        -   /rest/&lt;servicename&gt;/v1/welcomeBack

And two users – John Doe (jd6666) and Mary Jane (mj7777) – need
permissions to access those APIs.

-   -   -   John Doe will also receive admin permissions and the ability
            to access all resources using all HTTP methods
        -   Mary Jane will get limited permissions, allowing her to
            access resources for the"
            -   "Hello" endpoint, using GET or PUT methods, 
            -   Two "goodbye" methods, using POST
            -   Root (" / ") endpoint, using all methods.

To set them up, follow steps 1-4 listed above, then...

Step 1 :

Create two roles, one to assign to John Doe and another for Mary Jane.
Create and assign the role, "com.att.ajsc.entrycardemo.admin" to John
Doe. Create and assign the role, "com.att.ajsc.entrycardemo.user" to
Mary Jane. Use the following commands:

 

 

``` java
role create com.att.ajsc.ansc-admin
role user add com.att.ajsc.ansc-admin jd6666@csp.att.com
 
role create com.att.ajsc.ansc
role user add com.att.ajsc.ansc mj7777@csp.att.com
```

 

***<span class="underline">Step 2</span>*** :

Create permissions for John Doe and Mary Jane.

As mentioned, the "type" component, all of an application's permissions
<span class="underline">***must***</span> be the same. Therefore, define
the permissions' type as "com.att.ajsc.user."

John Doe can access every resource with every method. You can achieve
that with a single permission rule, as follows:

-   -   -   The permission's "instance" component (the URL-pattern) must
            be a pattern that matches every incoming request URL; in
            other words a wildcard match such as " /\* ."
        -   The permission's "action" component should allow all HTTP
            methods. You can specify these in comma-separated list form
            (GET,PUT,POST,DELETE), or you can simply use the keyword
            "ALL," denoting access for all methods.

The command used to create that permission looks like this:

 

 

``` java
perm create com.att.ajsc.user-admin /rest/<servicename>/* ALL
```

 

Mary Jane can access resources for the 'hello' endpoint with GET or PUT
method, and the two "goodbye" endpoints with POST method. For this, use
two permission rules. Again, use the same 'type' component for these
permissions as before, as they're still associated with the application.

 

 

 

``` java
perm create com.att.ajsc.user /rest/v1/hello GET,PUT
perm create com.att.ajsc.user /rest/v1/goodbye/* POST
perm create com.att.ajsc.user-admin /rest/v1/* ALL
```

 

The first command allows for access to /restservices/v1/hello endpoint
with GET or PUT method

-   -   -   The second command allows for access to endpoints
            that **begins** **with **/rest/v1/goodbye (note the " **\***
            " in the command) with PUT method.
        -   The second permission allows the user to access both
            /rest/v1/goodbye and /restservices/v1/goodbye/customMessage.
        -   The third command allows for access to / endpoint with all
            methods.

***<span class="underline">  
</span>***

***<span class="underline">Step 3</span>*** :

Next, grant the permissions created to the respective roles from Step 1.

Grant the first permission (com.att.ajsc.user\|\*\|ALL) to
com.att.ajsc.user-admin role.

 

 

``` java
perm grant com.att.ajsc.ansc-admin /rest/v1/* ALL com.att.ajsc.user-admin
```

 

 

### Authorization Integration - Camunda

#### Prerequisites: 

-   -   -   Please generate [Cadi Keyfile and encrypted
            password](https://wiki.web.att.com/display/AJSCCamunda/Generate+Cadi+Keyfile+and+Keystore) for
            AAF
        -   Please follow the steps provided in [AAF
            Filter](https://wiki.web.att.com/display/ajsc/AAF+Filter) to
            enable AAF.

#### Steps to enable Camunda Authorization:

1) Enable Camunda aaf permissions by adding the camunda-aaf filter
dependency to your service/pom.xml file

 

 

**pom.xml**

``` java
<!-- To include AAF-Camunda Filter in your application after initialization, simply include the following dependency in your pom.xml. -->
<dependency>     
    <groupId>com.att.api.framework</groupId>     
    <artifactId>ajsc-camunda-aaf-filter</artifactId>     
    <version>200.x.x</version> 
</dependency>
```

 

2) Add ajsc-aaf-camunda.yaml configuration declaration in
application.properties

 

**opt/att/ajsc/config/application.properties**

``` java
#configure ajsc-aaf-camunda.yaml
camunda.aaf.permission.yaml=etc/ajsc-aaf-camunda.yaml
```

 

 

3) Provide your AAF Camunda configuration in ajsc-aaf-camunda.yaml as
described in below format.

 

 

**ajsc-aaf-camunda.yaml**

``` java
# Group Definitions - define Camunda Groups with their Authorizations
groupDefinitions:
  # Example: define sales group
  #   Provide Task List user authorizations:
  #   https://docs.camunda.org/manual/latest/webapps/admin/authorization-management/#grant-permission-to-start-processes-from-tasklist
  - camGroup: {id: sales, name: 'example group for human task demo'}
    camAuthorizations:
      - {resourceName: Application, resourceId: tasklist, permissions: ACCESS}
      - {resourceName: ProcessDefinition, permissions: 'READ,CREATE_INSTANCE'}
      - {resourceName: ProcessInstance, permissions: CREATE}
 
# Group Associations - mapping AAF Permissions to Camunda Groups
groupAssociation:
  # Example: assign users to the Camumda system defined camunda-admin group when users have the AAF Permission.
  - aafPermission: {type: com.att.ajsc.camunda.admin}
    camGroup: {id: camunda-admin}
  # Example: assign users to a sales group when users have the AAF Permission.
  - aafPermission: {type: com.att.ajsc.camunda.sales}
    camGroup: {id: sales, name: 'example group for human task demo'}
 
# Global Authorizations - declare Camunda Authorizations for all users
authorizationGlobal:
  # Example: give all users access to the Camunda Admin app so they can check their own access
  camAuthorizations:
      - {resourceName: Application, resourceId: admin, permissions: ACCESS}
      - {resourceName: Application, resourceId: welcome, permissions: ACCESS}
```

 

 

 

**AAF and Camunda Classes**

Camunda enumerations:

-   <https://docs.camunda.org/javadoc/camunda-bpm-platform/7.7/org/camunda/bpm/engine/authorization/Permissions.html>
-   <https://docs.camunda.org/javadoc/camunda-bpm-platform/7.7/org/camunda/bpm/engine/authorization/Resources.html>

 

#### Testing

##### Local Testing 

1.  1.  1.  Create a secret folder in your project workspace
            i.e. ${project\_workspace}/opt/att/ajsc/secret
        2.  Copy your keyfile and truststore2016.jks files
            to/opt/att/ajsc/secret folder as shown below  
            1.  ![](attachments/730471851/730472545.png){width="277"
                height="163"}
        3.  Alter the following properties inside
            etc/**cadi.properties** to specify the keyfile and trust
            store**  
            **
            1.  cadi\_keyfile=/opt/att/ajsc/secret/keyfile
            2.  cadi\_keystore=/opt/att/ajsc/secret/ truststore2016 .jks
        4.  Commit the files back to codecloud
        5.  Build and run the application

##### KubernetesTesting

In order to test AAF on Kubernetes (K8S), you will need to upload the
**keyfile** and **truststore** files as **secrets** on kubernetes. Use
the following process to upload these files:

 

1.  Clone the **\_playbook repository** created alongside your service
    repository at eco seed generation.
2.  Add the truststore and keyfiles inside the secrets/ folder in the
    playbook as shown in below  
    ![](attachments/730471851/730472546.png){width="425" height="160"}
3.  Commit the files back to codecloud.
4.  After you've changed and committed the secret files to codecloud,
    you can build the app using Jenkins pipeline and test on kubernetes.

#### Note:

Modify the Kubernetes ConfigMap property to specify the location and
name of the yaml file, such as

 

``` java
camunda.aaf.permission.yaml=/opt/att/ajsc/config/ajsc-aaf-camunda.yaml 
```

 

#### Example Yaml File

ajsc-aaf-camunda.yaml

### Implementing Monitoring Hooks

#### Prometheus Integration

Monitoring gives us the ability to observe our system's
state and address issues before they impact our business. Monitoring can
also help to optimize our users' experience.

To analyze data, first you need to extract metrics from your system -
like the Memory usage of a particular application instance.

Every service is different, and you can monitor many aspects of them.
Metrics can range from low-level resources like memory usage
to high-level business metrics like the number of signups. 

Prometheus in itself is a database. It can store four types of metrics
(numbers):

-   -   -   Counter- metric that can only count up
        -   Gauge- metric that can be set to any numeric value
        -   Histogram- a series of numbers that can be represented as a
            histogram in configurable buckets
        -   Summary- a series of numbers that can be represented as a
            collective unit 

A set of labels ties each metric together.  Each different combination
of labels produces a separate time series.

Prometheus uses a pull mechanism, meaning data does't get pushed to
Prometheus; it scrapes them from targets defined in its configuration
file.

You can visualize Prometheus metrics on its expression browser, using
its own query language, PromQL.  However, Grafana can generate
visualizations with better graphics, and more collectively analyze
different time series.

#### **Integration with ANSC**

This section includes steps for monitoring the ANSC service via
Prometheus.

To collect metrics from our ANSC application and expose it to
Prometheus, we used an NPM library called **prom-client.**

In the following example, we create a Counter type of metrics to get the
number of times a route has been accessed. 

If the user wants to export any service-level metrics from a generated
ANSC project, they can follow the 'example\_route\_served\_count'  or
'helloworld\_route\_served\_count' metrics, which they can find in the
generated ANSC project as a reference.

The code below adds 'example\_route\_served\_count'  metric to
'/metrics' route.  You can see below code in
src\\server\\routes\\example.js.

![](attachments/730471851/730472585.png){width="500"}

This code adds 'helloworld\_route\_served\_count' metric to '/metrics'
route.  You can see below code in src\\server\\routes\\helloworld.js

You can now see the sample response by accessing the /metrics endpoint.

Prometheus recommends some default metrics that you can collect by
calling collectDefaultMetrics().

You can get all metrics by running **register.metrics(),** which will
output a string for prometheus to consume.

### **Kubernetes integration **

Prometheus offers built-in Kubernetes integration capable of discovering
Kubernetes resources like Nodes, Services, and Pods, while scraping
metrics from them.

The Prometheus server needs to know about the endpoint and the server
port where metrics are exported.

#### Generated ANSC service includes the following configuration in the deployment file.

![](attachments/730471851/730472588.png){width="500"}

In ANSC, Prometheus is set to **false** by default**. ** **C**hange it
to **true** by editing the deployment.yaml on Kubernetes.

![](attachments/730471851/730472589.png){width="500"}

#### Verify exported metric labels on Prometheus dashboard in the cluster

Sample service Deployed on K8s
cluster [https://zlp22248.vci.att.com/](http://zlp22248.vci.att.com/prometheus)

 Prometheus end point for this cluster
is: <http://zlp22248.vci.att.com/prometheus>

Verify your exported metric labels are available in the filter

#### Grafana

Create an application-specific Grafana dashboard to see
application-exported metric graphs only. To create a Grafana dashboard,
follow https://prometheus.io/docs/visualization/grafana/.

![](attachments/730471851/730472591.png){width="500"}

We can see all other cluster-related metric graphs at the
Kubernetes dashboard.

![](attachments/730471851/730472592.png){width="500" height="390"}

### Logging Standard Events

 

### Making Configuration Portable and Localizable - AJSC and Camunda

ConfigMaps, used to manage dynamic configuration files and secret files,
can modify and reload them without building the microService Docker
image.   
It also helps to bind environment-specific properties into configuration
files.

#### Prerequisite

• MicroService project is already generated using ECO Seed template  
• Complete all ECO System Connections and Pipeline Configurations

#### Generated microService Project Structure

Every microService generated using ECO Seed template will generate three
CodeCloud repositories under the selected CodeCloud Git repo.  
(If the mS opted to use a different playbook, then playbook repo will
not generate. The user will have to provide the playbook Git repo URL in
pipeline.)

1.  mS Project repo
2.  mS\_configrole repo
3.  mS\_playbook repo

![](attachments/730471851/730472595.png){.image-left width="300"}

 

 

 

 

#### \_configrole Structure

The \_configrole repo consists of deployment files (used by Ansible API
for deployment process) and ConfigMap files (template files that can
bind with playbook inventory values based on the environment). See the
project structure to the right.

1.  **templates/configs** : Place the dynamic configuration files under
    this directory. Files under this directory, created as Kubernetes
    ConfigMaps (named &lt;mS&gt;-configs for Ex.
    AjscBundleconfigmapB-configs) are mounted as **'opt/att/ajsc/etc'**
    volume in Kubernetes during deployment.  So the microService can
    access these files through this volume mount.
2.  **templates/k8s** : Kubernetes deployment and service yaml files go
    in this directory. These yaml files use the dynamic properties from
    JenkinsFile and playbook inventory.
3.  **tasks/main.yaml** : Used to delete and create ConfigMaps and
    secrets, this yaml file also deploys microServices in each host
    defined in the playbook inventory.
4.  **defaults/main.yml:** Define default values for the dynamic
    variables here.  The values defined in playbook inventory (if
    defined) will override this.

 

 

Note

 Based on the requirement, corresponding service can
modify/customize these files accordingly

 

 

![](attachments/730471851/730472596.png){width="300" height="322"}

#### \_playbook Structure

The \_playbook repo consists of inventory files based on environment and
secrets. You can see the project structure in the image on the right.

1.  **secrets** : Place all security files like .jks files or keyfile
    under this directory. Files under this directory are created as
    Kubernetes secrets (with the name &lt;mS&gt; for Ex.
    AjscBundleConfigmapB ) and mounted as **'opt/att/ajsc/security'**
    volume in Kubernetes during deployment.  So microService can access
    these files through this volume mount.
2.  **inventory** : This directory holds the dynamic binding properties
    based on the environment and Kubernetes cluster/hosts. Each
    environment (dev, test, prod) has a directory and has:
    1.  **hosts** : In this file, we can specify the list of hosts where
        deployment has to happen.
    2.  **group\_vars/all** : This file holds the dynamic properties
        common to all hosts under the corresponding environment.
    3.  **host\_vars** : This directory contains one file per host
        defined in 'hosts' file, which contains the dynamic properties
        for that specific host.

![](attachments/730471851/730472597.png){width="300"}

#### Deployment & Verification

1.  Configure the deployment pipeline in Eco, with PHASE as
    BUILD\_DEPLOY or DEPLOY if you have already built your docker image.
    1.  You can override Kube.namespace by providing ANS\_NAMESPACE.
        (see image)
2.  Start a pipeline instance, check the logs on Jenkins server or wait
    for notification email.  
3.  Once the deployment succeeds, you can verify the ConfigMaps,
    secrets, deployment, pod and service are created in the
    corresponding Kubernetes cluster.

![](attachments/730471851/730472598.png){height="250"}

#### References

GRM Edge Wiki :  <https://wiki.web.att.com/display/cdp/GRMEdge>

Ansible API / Configuration Management Process : [Configuration
Management
Process](https://wiki.web.att.com/display/cdp/Configuration+Management+Process)

 

### Making Configuration Portable and Localizable - ANSC

ConfigMaps, used to manage dynamic configuration files and secret files,
can modify and reload them without building the microService Docker
image.  It also helps to bind environment-specific properties into
configuration files.

#### Prerequisite

• MicroService project is already generated using ECO Seed template  
• Complete all ECO System Connections and Pipeline Configurations

#### Generated microService Project Structure

Every microService generated using ECO Seed template will generate three
CodeCloud repositories under the selected CodeCloud Git repo. (If the mS
opted to use a different playbook, then playbook repo will not generate.
The user will have to provide the playbook Git repo URL in pipeline)

1.  mS Project repo
2.  mS\_configrole repo
3.  mS\_playbook repo 

  
![](attachments/730471851/730472599.png){width="300"}

#### \_configrole Structure

The \_configrole repo consists of deployment files (used by Ansible API
for deployment process) and ConfigMap files (template files that can
bind with playbook inventory values based on the environment). 

1.  **templates/configs** : Place the dynamic configuration files under
    this directory. Files under this directory, created as Kubernetes
    ConfigMaps (named &lt;mS&gt;-configs for Ex. anscseedbundle-configs)
    are mounted as **'/var/www/config-map'** volume in Kubernetes during
    deployment.  So the microService can access these files through this
    volume mount.
2.  **templates/k8s** : Kubernetes deployment and service yaml files go
    in this directory. These yaml files use the dynamic properties from
    JenkinsFile and playbook inventory.
3.  **tasks/main.yaml** : Used to delete and create ConfigMaps and
    secrets, this yaml file also deploys microServices in each host
    defined in the playbook inventory.
4.  **defaults/main.yml:** Define default values for the dynamic
    variables here.  The values defined in playbook inventory (if
    defined) will override this.

![](attachments/730471851/730472600.png){width="300"}

 

#### \_playbook Structure

The \_playbook repo consists of inventory files based on environment and
secrets.

1.  **secrets** : Place all security files like .jks files or keyfile
    under this directory. Files under this directory are created as
    Kubernetes secrets (with the name &lt;mS&gt; for Ex. anscseedbundle)
    and mounted as **'/var/www/secrets'** volume in Kubernetes during
    deployment.  So microService can access these files through this
    volume mount.
2.  **inventory** : This directory holds the dynamic binding properties
    based on the environment and Kubernetes cluster/hosts. Each
    environment (dev, test, prod) has a directory and has:
    1.  **hosts **: In this file, we can specify the list of hosts where
        deployment has to happen.
    2.  **group\_vars/all** : This file holds the dynamic properties
        common to all hosts under the corresponding environment.
    3.  **host\_vars** : This directory contains one file per host
        defined in 'hosts' file, which contains the dynamic properties
        for that specific host.

  
  
![](attachments/730471851/730472601.png){width="400"}

 

#### Deployment & Verification

1.  Configure the deployment pipeline in Eco, with PHASE as
    BUILD\_DEPLOY or DEPLOY if you have already built your docker image.
    1.  You can override Kube.namespace by providing ANS\_NAMESPACE.
        (see image)
2.  Start a pipeline instance, check the logs on Jenkins server or wait
    for notification email. 
3.  Once the deployment succeeds, you can verify the ConfigMaps,
    secrets, deployment, pod and service are created in the
    corresponding Kubernetes cluster

  
![](attachments/730471851/730472602.png){height="250"}

 

#### References

GRM Edge Wiki
:  <https://wiki.web.att.com/display/cdp/GRMEdge>          

Ansible API / Configuration Management Process : [Configuration
Management
Process](https://wiki.web.att.com/display/cdp/Configuration+Management+Process)

### Bad Practices 

------------------------------------------------------------------------

## 9. Implementing Test Cases

Alongside delivering your code, it is extremely important to implement
test cases that will validate your code with the highest level of code
coverage as possible.  Typically you will need to implement 3 or 4 types
of test cases.  With CI/CD, the goal is to implement these test cases in
a fully automated fashion where the pipeline, not humans, can run AND
interpret the results automatically.  This allows teams to greatly
increase their speed, quality, and consistency.

### Unit Test Cases

### Contract Test Cases

Refer to the [Contract Testing User
Guide](https://wiki.web.att.com/display/msTAF/Contract+Testing+User+Guide)for
more information...

### Functional Test Cases

PLE has these two courses available on contract-based testing:

-   -   -   [MicroServices Contract Testing Deep Dive -
            61970413](http://ple.web.att.com/#/course/61970413)
        -   [microServices Test Automation Overview -
            61970412](http://ple.web.att.com/#/course/61970412)

Visit this wiki page that defines the guidelines for using
contract-based testing (Contract Testing User Guide)

### UI Test Cases 

User Interface Testing is a testing technique to identify defects in
software under test using the application's Graphical User Interface
\[GUI\].

#### GUI testing can be done three ways:

-   -   -   **Manual Based Testing**: Testers manually check graphical
            screens in conformance with requirements stated in the
            business requirements document.
        -   **Record and Replay**: Performed using automation tools in 2
            steps. During Record, test steps are captured by the
            automation tool. During playback, the recorded test steps
            are executed on the Application Under Test. QTP is an
            example of such a tool.
        -   **Model Based Testing** **:** A model is a graphical
            description of system behavior. Models help generate
            efficient test cases using the system requirements.
            Model-based testing is an evolving technique for generating
            test cases from requirements. Its main advantage, compared
            with the above methods, is it can determine undesirable
            states your GUI can attain.

**Following are open-source tools available to conduct GUI Testing**.

-   -   -   -   Selenium
            -   AutoHotKey
            -   Sikuli
            -   Water
            -   Robot Framework
            -   Dojo Toolkit

The procedures explained here use JWebUnit along with Junit4 for
enabling UI Testing during Maven Build phase.

#### Steps to Enable or write UI Test Cases

1) Add **Jwebunit** dependency to the micro service pom.xml, with test
scope.

 

**Dependency**

``` java
<dependency>
             <groupId>net.sourceforge.jwebunit</groupId>
             <artifactId>jwebunit-htmlunit-plugin</artifactId>
             <version>3.3</version>
             <scope>test</scope>         
</dependency>    
```

 

2) Create the test class under service/src/test/java directory and write
the test cases. See the sample class below.

 

**Sample Test Class**

``` java
import net.sourceforge.jwebunit.junit.WebTester;
public class ExampleWebTestCase {
     private WebTester tester;

    @Before
    public void prepare() {
         tester = new WebTester();
         tester.setBaseUrl(http://localhost:8080/test);
     }
 
     @Test
     public void test1() {
         tester.beginAt("home.xhtml"); //Open the browser on http://localhost:8080/test/home.xhtml
         tester.clickLink("login");
         tester.assertTitleEquals("Login");
         tester.setTextField("username", "test");
         tester.setTextField("password", "test123");
         tester.submit();
         tester.assertTitleEquals("Welcome, test!");
     }
 }
```

 

3) Run mvn install to run the tests.

#### Resources

-   -   -   [https://jwebunit.github.io/jwebunit/apidocs/index.html](index)
        -   <https://jwebunit.github.io/jwebunit/quickstart.html>
        -   <https://dzone.com/articles/web-testing-bdd-style-jwebunit?javalobby%2Ffrontpage(Javalobby%2FJavaZone>)

### Bad Practices

It takes some effort to write good, effective test cases.  While it’s
not hard to write a test case, especially a bad one,

a poor test case adds no value to the project and can create extra work,
complexity, costs, and delays.

See some of the most common test-case-writing mistakes below.

#### Write for Supportability

Test cases are as much a part of the source code as any file that
implements business function.  They persist for the life of their tested
function, so they can work for a long time.  Because functionality
changes over time, other developers will have to support your test
cases. 

Don’t make assumptions about the understanding of what the test case
does.  Be explicit; include documentation describing what it tests, its
expected outcomes, and how it works in general.  This will help anyone
later on with fixing or extending the case.

Test cases must use the same coding conventions and standards as the
rest of the product.  They are after all part of the product.  Using
"tricky" code helps no one, so keep them clear, understandable, and
supportable by others.

#### Dependencies Between Test Cases

When one test case depends on the outcome or state set up by another, it
results in a fragile and unpredictable condition.  It may work under
very specific circumstances, but will fail elsewhere.  These
dependencies must not exist.  Any test case must be able to perform
separately and still function correctly.  Every test case must be a
self-contained test.

This can happen accidentally; for example if a test case doesn’t reset
the system’s state before testing it.  Someone may have inadvertently
coded it to rely on the state remaining in some condition based on a
previous test case.  To prevent accidental test case dependency, every
test case must ensure the predictable and consistent state of the
system/component/object prior to testing.  In Junit, use "@Before"
methods to do this.

#### Reliance on Order of Execution

Test cases must be able to perform in any order at any time. One test
case must not depend on another running first. 

When running in automated harnesses, they may not have a predicable
order, and the order could change from one run or platform to another.

#### Not Testing the Desired Functionality

Write test cases to test a specific function.  All too often, a system’s
quality is measured by the number of existing test cases.  This is a
very poor metric because it encourages people to develop test cases just
to inflate their perception of a quality product.

Instead, a test case should test one, and only one functional capability
of a product or component.  Test cases can be either positive or
negative, but they should never try to do both.

#### Duplicate Testing

Creating multiple test cases to test the same function results in
wastes, delays, and increased costs.  It’s not at all hard to do,
especially as the project progresses.  To avoid this, structure your
test cases by functional area or components, and ensure that you test
functions by the minimum number of test cases.  Using code coverage
reports and adjusting test cases to improve coverage will help eliminate
duplicate testing.

#### Non-portable Tests

Test cases MUST be portable!  You have no way to know what environment
the test cases may run on. They should have the ability to run on every
developer’s workstation, as well as the build systems, and possibly as
part of formal testing performed by a testing team.  This means that
test cases must not rely on any environment, specific software product,
or configuration specific to any one environment.  Structure test cases
so that they use the standard tools and frameworks that are part of the
project and automatically included when building it for testing (like
with Maven).  No developer can ever inject personalized software or
configurations that are not part of the project standard, and therefore
unique to only their workstation.

#### Ignoring Exceptions

The Exceptions mechanism indicates abnormal conditions.  Test cases
should never catch and ignore exceptions, as it could report inaccurate
or false positive results that could impact product quality.

In the case of a test framework like JUnit, declare on the test case any
exceptions that can be thrown from the component under test.  The test
runner framework will catch the exceptions and report the appropriate
failures.  If you expect an exception as part of the test case (a
positive result), then use the appropriate annotations to tell the test
runner framework, and it will handle it correctly.

In some cases, the test may need to catch an exception.  As part of the
try-catch, use assertions to test if it handled the exceptional state
correctly (a try-catch is a programmatic way to execute statements and
handle any exceptions that arise from them).  In this case, the catch
should be for the most explicit exception classes possible.

#### Excessive Setup

Test cases, especially when used in a C/I (Continuous Integration)
environment, must be fast and not excessively complex, and shouldn’t
perform excessive setup and initialization.  The presence of excessive
setup usually means that the test is performing too much, or is relying
on complex data stores or facilities that mock or other capabilities
could simplify. 

Sometimes the setup may reset a system state unrelated to the test.  In
this case, the extra work to do the setup/reset is wasteful, as it has
no impact on the test at all.

If many test cases in the same class (such as JUnit) share a setup, but
the requirements for it vary from test to test, you should create
separate test classes. This would make the tests easier, and the setup
more understandable and specialized for tests that need it.

#### Dependencies on External Resources

Most application components utilize data bases, messaging frameworks, UI
frameworks, security frameworks, and more.  These dependencies add
unnecessary complexity to the test environment.  The test needs to
ensure correct component behavior, given the appropriate inputs and the
state of the component.  It does not need to test the data store or
messaging mechanisms; they may be too complex and require too much
initialization.  Using a facility such as Mock would allow you to insert
a simulation of these facilities that would provide the appropriate
input to the component. It’s also easier and less complex to use and
initialize.

#### Excessive Logging

Use the test framework's ability to report on test failures, rather than
rely on logging.  In JUnit’s case, every "assertion" can include a
message as the first argument.  Written to the output when the assertion
fails (a failure message), this message should provide the information
needed to know why the test failed.

#### Testing Irrelevant Functionality

Getters and setters almost never need testing.  If an object’s state
needs testing, it can happen once in a test case that tests the class’s
creation aspects.  Likewise, a class often has functions that don’t need
testing because they don’t impact its operation (such as toString).

Other methods may exercise lower-level methods.  In that case, you can
test the higher-level methods to test the lower-level methods.  If using
this approach adequately tests the lower-level method (verified by code
coverage), then any test that uses the lower method is superfluous and
wasteful.

#### Testing More than One Function

A test case must test one, and only one, functional capability of the
component.  Testing more than one functional capability impacts other
developers’ comprehension and supportability of the test case, risking
duplicate test cases and other issues.

#### Testing Only Positive Outcomes

Test cases can be either positive or negative.  A positive one tests a
valid condition, expecting the component to succeed.  A negative one
passes known invalid data or state to the component, expecting it to
fail.  Both types are important and should be included.  However, many
developers only write positive test cases because it’s easier to think
in the positive case.  This results in incomplete testing; they need to
use negative cases as well.

#### Not Testing Boundary Conditions

Most software mistakes occur at the boundaries between valid and invalid
data.  For example, if a component expects input with a length from 1 to
20 characters, and an error exists in the length checking, it may
accidentally accept a value of 21 characters.  Likewise, it might
incorrectly reject a value with a length of 19.  Known collectively as
"off by one" errors, these are extremely easy to accidentally code.  You
should structure test cases to test on the boundaries of a component, as
well as positive and negative cases.

#### Combining Positive and Negative Test Cases

A test case should either be positive, or negative, but not both.  A
test case should test one functional capability, and in one mode
(positive or negative) only.

#### Insufficient Information in the Event of a Test Failure

When tests fail (and they will), they need to provide enough information
to understand why.  Many write test cases to use assertions, without the
use of the failure message.  This does not help developers correct the
failure, either to determine if the test is invalid or the tested
functionality is broken.  Use meaningful messages and tell the test case
user what went wrong.

#### Reliance on Manual Processes or Setup

No test case should EVER rely on external manual processes, procedures,
or activities of any kind.  Test cases must have the ability to run
stand-alone, with automation, on any platform at any time, anywhere.

#### Not Correctly Resetting State Between Tests

Every test case must be able to perform individually.  This means that
the system/component must be put into a predictable initial state, and
the test executed based on that condition.  If tests don’t do this, then
dependencies can form between them, and when the tests run in different
order, they’ll have different results.  This makes the tests
unpredictable and useless for predicting software quality.  To prevent
accidental test case dependency, every test case must ensure that the
system/component/object is in a predictable and consistent state prior
to testing.  In JUnit, use "@Before" methods to do this.

#### Not Using Code Coverage to Verify Test Coverage

When writing test cases, it’s easy to assume that you’re testing all of
the functional capability’s paths. However in reality, it’s very
difficult to determine the actual path being tested, and you MUST use
code coverage tools and reports to confirm the test.

#### Complexity

Make your tests as simple and understandable as possible. They should
test one functional capability of a component, and they must not mix
both positive and negative te sting.

 

------------------------------------------------------------------------

## 10. Pipeline Execution

------------------------------------------------------------------------

## 11. Exposing Endpoints for Clients and Users

------------------------------------------------------------------------

## 12. Creating Environment and Location Specific Configurations

------------------------------------------------------------------------

## 13. Troubleshooting

## Attachments:

![](images/icons/bullet_blue.gif){width="8" height="8"} [image2018-2-9
15:30:33.png](attachments/730471851/730471777.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2018-1-17
9:46:29.png](attachments/730471851/730471848.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2018-1-17
11:11:10.png](attachments/730471851/730471849.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [event
processing.png](attachments/730471851/730472352.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Heterogeneous
Batch Refactoring.png](attachments/730471851/730472365.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[testing1.png](attachments/730471851/730472523.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[testing2.png](attachments/730471851/730472524.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[code2flow\_18cde.png](attachments/730471851/730472527.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[token.PNG](attachments/730471851/730472529.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[enfocer.PNG](attachments/730471851/730472528.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2017-3-6
13:17:58.png](attachments/730471851/730472531.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2017-3-6
13:24:56.png](attachments/730471851/730472539.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[aafroutes.PNG](attachments/730471851/730472540.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[aafroutes2.PNG](attachments/730471851/730472541.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[userpermission.PNG](attachments/730471851/730472542.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2018-1-5
12:45:53.png](attachments/730471851/730472545.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2018-1-5
12:49:34.png](attachments/730471851/730472546.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[helloprom.PNG](attachments/730471851/730472586.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[exampleprom.PNG](attachments/730471851/730472585.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[prom.PNG](attachments/730471851/730472587.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[scrape.PNG](attachments/730471851/730472588.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[k8sprom.PNG](attachments/730471851/730472589.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2017-8-22
22\_13\_3.png](attachments/730471851/730472590.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2017-8-23
9\_11\_44.png](attachments/730471851/730472591.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2017-8-23
9\_15\_33.png](attachments/730471851/730472592.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2017-9-1
15:30:34.png](attachments/730471851/730472596.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2017-9-1
14:44:56.png](attachments/730471851/730472597.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[3configmaps.png](attachments/730471851/730472595.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2017-11-16
10:16:44.png](attachments/730471851/730472598.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[seedbundle.PNG](attachments/730471851/730472599.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[configrole.PNG](attachments/730471851/730472600.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[playbook.PNG](attachments/730471851/730472601.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [image2018-1-24
14:27:4.png](attachments/730471851/730472602.png) (image/png)  
