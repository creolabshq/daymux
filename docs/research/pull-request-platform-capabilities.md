# What GitHub.com and GitLab let Daymux read and do on a pull request

Research for [What can Daymux read and do on a pull request at each code platform?](https://github.com/creolabshq/daymux/issues/29). Pages read on **2026-12-18**. Public documentation and public source code only: no sign-in, no account data, no API call with credentials.

The rules being checked are those of [Quelle prochaine action afficher pour chaque pull request ?](https://github.com/creolabshq/daymux/issues/11#issuecomment-7853214708) and the access rules of [Quels services et appareils faut-il prendre en charge à chaque étape ?](https://github.com/creolabshq/daymux/issues/6#issuecomment-7852749863).

## How to read this document

- The first five sections are the answer. Parts A and B hold the evidence: every claim there carries a source link and a verbatim quote.
- "Pull request" covers GitLab merge requests, as in the glossary. Part B keeps GitLab's own words where it quotes or names an interface.
- The three reference services are GitHub.com, GitLab.com and a GitLab instance hosted by an organization. The last one runs the version and the plan its organization chose, so Part B gives the plan and the version for each fact.
- In Parts A and B a claim is **documented** when the platform states it, **inferred** when it follows from documented facts, **from source code** when it was read in GitLab's public code and not in its documentation, and listed under **Unverified** when no primary source settles it.
- GitHub has two interfaces for applications, REST and GraphQL. Several facts exist in only one of them. This is said where it matters.
- Many facts are recent. GitHub's stacked pull requests, its new merge interface and GitLab's fine-grained tokens all date from 2026.
- Checks made on the quotes. Part A: 363 quoted fragments were compared by script with the saved pages, with no mismatch. Part B: 526 of 562 fragments matched by script. The other 36 are text standing between two quotes, or sentences cut by a link, an icon or a line break, and those that carry a consequence were read by hand. Then 44 pages and files carrying the most consequential claims were fetched a second time, independently, and matched: among them GitHub's public GraphQL schema, its pull request, review, stack, token, OAuth and organization policy pages, and GitLab's merge request, approval, review, token, OAuth, merge train and stack pages, plus the source file that handles a renewed review request.
- Section letters cited after "Part A" or "Part B" refer to that part.

## Answer in brief

With read access, all three give what a pending step needs, with two exceptions. GitHub never tells an application why it blocks a merge. No platform dates the moment a pull request became mergeable. Merging and approving exist at all three and need write access.

| What Daymux needs | GitHub.com | GitLab.com | GitLab hosted by an organization |
| --- | --- | --- | --- |
| My open pull requests, across repositories | Yes. One search covers every repository the credential reaches, up to 1,000 results. | Yes. One request covers every project. | Same. |
| Review requests addressed to me by name | Yes, told apart from a request to a team I belong to. A request made because I own the code is marked. The dated history entry of a request names who asked, person or bot. | Yes. A reviewer is always a person: GitLab has no request to a team. The list of reviewers does not say who asked. | Same. The direct filter is documented from 18.4. Filtering by reviewer name works before. |
| Whether I can merge now | In pieces: conflict or not, one overall state (clean, blocked, behind, unstable, unknown), my role, whether I may bypass the rules. No single answer, and no reason when the state is "blocked". | Yes: whether I am allowed to merge, and one named reason when the pull request cannot merge, out of 24 documented. Both are worked out in the background, so a list can be out of date. | Same from 15.6. Several reasons were renamed or dropped across versions, so an older instance answers with other names. |
| Each check, its state, required or not | Yes. Each check with its state, start and end, and whether this pull request requires it. GraphQL only. | Each job with its state and whether it is allowed to fail. "Required" is not per check: a project requires the whole pipeline to succeed, or does not. | Same. Checks answered by an outside service, with their own "must pass" setting, exist on the Ultimate plan only. |
| A required check that has not reported | Not given as an item. Daymux compares the list of required checks, which a reader can obtain, with the checks that reported. | No equivalent. A project that requires a pipeline and has none cannot merge. The name of the reason returned then is not documented. | Same. On Ultimate, an outside check that has not answered is "pending", then failed after two minutes. |
| Review threads, resolved or not | Yes, with who resolved it and no time. GraphQL only. | Yes, with who and when. | Same. |
| An outstanding change request, and whether review was asked again | Yes. Each reviewer's latest review with its time, and each pending request with its time. After I ask again, the reviewer is requested again while their change request stays until they review again or it is dismissed. That last reading is inferred. | Yes. Each reviewer has a state: awaiting review, review started, reviewed, changes requested, approved. Asking again puts the reviewer back to "awaiting review" and removes their approval. That is read in the source code: the documentation is silent. | From 16.9. A change request blocks the merge from 17.3, on Premium and Ultimate only. |
| Draft | Yes. | Yes. | Yes. |
| The pull request another one is stacked on | Yes for a stack declared to GitHub, generally available since 2026-10-06: the stack, its base and each position. A chain of branches not declared as a stack is inferred from branch names. | Yes. GitLab detects a stack by itself when one pull request targets the branch of another by the same author. GraphQL only. | From 19.1. Before, inferred from branch names. Explicit "blocked by" links between pull requests are Premium and Ultimate. |
| Auto-merge and merge queue | Yes. Auto-merge with who and when. A queue entry with its state, its position and an estimated time. Queue: GraphQL only. | Auto-merge: yes, with who and no time. Merge trains, GitLab's queue: Premium and Ultimate, with the position. | Same. |
| Size of the change | Files, lines added, lines removed. | The same three through GraphQL. REST gives one count, capped at "1000+". | Same. |
| The time a state was reached | Dated: review requested, review given, check finished, marked ready or draft, auto-merge set, entered the queue, joined a stack. Not dated: became mergeable, conflict appeared, merge blocked, thread resolved. | Dated: became a reviewer, approved (from 18.4), thread resolved, pipeline finished, entered the merge train. Not dated: became mergeable, reason changed, marked ready or draft, changes requested, review asked again. | Same. |
| Merge | Yes, with write access. GitHub checks the rules again and can be told which version to merge. No "default method of the repository" can be read. | Yes, with write access. Always with the project's method: the caller cannot choose. Same guard on the version. | Same. |
| Approve a known version, without comment | Yes, with write access. The approval records the version. GitHub does not document refusing an outdated version. | Yes, with write access. GitLab refuses when the version or the changes moved. Impossible where the project demands re-authentication and the group forces single sign-on. | Same. The documentation marks approving through the interface as Premium from 16.0 to 19.1 and as all plans from 19.2. |

Three decided rules cannot be applied as written, all three at GitHub.com: the stacked pull request that waits for the one below, the repository's default merge method, and write access as a grant separate from read access. They are detailed in "How the decided rules hold".

## Access routes

### GitHub.com

Four kinds of credential exist. What matters is who can grant each one alone, and whether it can read private repositories without being able to write.

| Credential | Read without write | My own repositories | Repositories of an organization I belong to and do not own |
| --- | --- | --- | --- |
| Personal token, classic | No. One scope gives read and write together. | Alone. | Alone by default. The organization can forbid these tokens. Where it uses single sign-on, I authorize the token myself. |
| Sign-in to an OAuth application | No. The same single scope. | Alone. | New organizations block every application they have not approved. I can only ask an owner, and owners can switch requests off. |
| Personal token, fine-grained | Yes. | Alone. | By default an owner must approve each token. One token covers one owner, so one token per organization. |
| Sign-in to a GitHub App | Yes. | Alone, once I installed the app on my account. | Only where an owner, or a repository administrator the owners allow, installed the app. |

- **Reading alone everywhere means a classic token, and it also writes.** It reaches everything I can reach in every organization. The two credentials that can be limited to reading need an owner's action wherever I am a plain member. As an owner of the organization I can do all of it alone. Part A, sections A.1 to A.5.
- **Limits of the fine-grained token.** It cannot use GitHub's documented route for reading checks, cannot read notifications, does not work on a repository where I am only an outside collaborator, and cannot write to other people's public repositories. Whether it reads checks through GraphQL is not documented. Part A, section A.3.
- **Write access is two grants where grants are fine.** Merging needs the permission that also allows pushing code. Approving needs the permission to write on pull requests. With a classic token or an OAuth application, both come with reading. Part A, sections C.1 and C.2.
- **Expiry.** For applications registered from 2027-01-05, a sign-in lasts eight hours and is renewed silently, until six months pass without use. Fine-grained tokens that reach an organization must expire within 366 days by default. Part A, sections A.1 and A.3.
- **Learning of changes.** Being told by GitHub needs administrator rights on the repository or an installed GitHub App. Otherwise Daymux asks at intervals. The allowance is 5,000 requests an hour on REST, shared by all my tokens, 5,000 points an hour on GraphQL, and 30 searches a minute. A preview opened on 2026-11-17 lets a personal credential subscribe to one pull request at a time, 100 at most, each for 24 hours, behind a waiting list. Part A, section B.12.
- **Two interfaces.** Thread resolution, the merge queue, the review decision, "required" on a check and my rights on a pull request exist in GraphQL only. Lists in REST carry neither the size nor whether the pull request can merge. Part A, "Gaps and differences that matter".

### GitLab.com

- **Reading alone: yes.** A personal token limited to reading, or a sign-in to an application that asks for reading only. Either covers every group and project I can reach. Part B, sections A.1 and A.2.
- **Writing alone: yes.** The classic write scope opens everything I can do on the platform. Since 19.2 a fine-grained personal token can carry "merge" and "approve" as two separate permissions. The same granularity for a sign-in to an application sits behind a switch that is off. Part B, sections A.1 and A.2.
- **Expiry.** A personal token lasts 365 days at most by default. A sign-in to an application gives two-hour tokens renewed silently. Part B, sections A.1 and A.2.
- **What a group owner can do.** Disable personal tokens for the accounts the organization manages, restrict access by network address, or accept fine-grained tokens only. The first two are Premium and Ultimate settings. Single sign-on enforced by a group "does not apply to API requests". Part B, sections A.1 and A.3.
- **Learning of changes.** Being told by GitLab needs the Maintainer or Owner role. Otherwise Daymux asks at intervals, within 5,000 requests an hour for each person. No way to ask "only if it changed" is documented. The to-do list is a dated signal for a review requested, a review given, a failed pipeline and a pull request that can no longer merge. It has no "can now merge". Part B, section B.12.

### A GitLab instance hosted by an organization

The interface is the same as GitLab.com, with these differences. Part B, "Differences between GitLab.com and Self-Managed that matter".

- **Its own address**, possibly under a path of the organization's site.
- **Its own version and plan.** A fact introduced in a later version is absent. An instance running the free Community Edition returns less about approvals.
- **A personal token is the route that needs nobody.** An administrator can disable personal tokens (Premium and Ultimate, from 17.3) or shorten their life.
- **A sign-in to an application needs that application to exist on the instance.** I can register it there myself unless the administrator turned that off. GitLab pre-registers its own tools only.
- **Request limits** are off by default and are whatever the administrator sets.
- **Reaching the instance from outside the organization's network** is not something public documentation can settle.

## How the decided rules hold

### Which pull requests Daymux follows

Decided: my open pull requests and the review requests addressed to me by name. A review asked of a team is not followed.

- **GitHub.com: holds.** A request by name and a request to one of my teams are two different searches and two different kinds of entry. Part A, section B.2.
- **GitLab: holds, with nothing to exclude.** Only people are reviewers. Being one of the people a group rule allows to approve is another notion and is not a request. Part B, section B.2.

### The pending step when the platform blocks a merge

Decided: "Merge blocked · reason unknown" when the platform blocks the merge and gives no readable reason.

- **GitHub.com: this is the normal case, not an edge case.** "Blocked" comes alone. Daymux can rebuild the cause from what it reads separately: draft, conflict, branch behind, the review decision, each required check, and open discussions where the repository requires them resolved. A reader can also obtain the rules that apply to the branch. When the cause is in none of these, the pending step is "reason unknown". GitHub's own page lists the blockers since a preview dated 2026-03-05, which announced nothing for applications. Part A, section B.3.
- **GitLab: the platform names the reason.** REST gives one reason at a time. GraphQL gives every check with its own result, as an experiment since 16.5. "Reason unknown" is left for a value Daymux does not know, which happens across versions. Part B, section B.3.

### Mergeable

Decided: an own pull request is mergeable when I can merge it now with one of my identities, judged by my rights on the platform and not by the access Daymux holds.

- **GitHub.com: holds, assembled by Daymux.** My role on the repository is readable. "Now" is the sum of the facts above.
- **GitLab: holds, more directly.** One answer says I am allowed to merge, another says nothing blocks. REST gives the first on a single pull request only. GraphQL gives it on every one. Who may merge into a protected branch is readable. Part B, section B.3.
- **Both work out mergeability in the background.** Just after a push the answer is "unknown" or "checking". GitLab adds that a list may not refresh it. This is the decided "unknown", never read as passed.
- **Rights are per identity.** Each credential answers for its own account, which is what merging through the identity that has the right needs.

### Checks: required, optional, expected

Decided: a failed check the platform does not require leaves the pull request mergeable. An unknown check never counts as passed. "Checks unknown" differs from running, failed and "no checks on this repository".

- **GitHub.com: holds.** Each check says whether this pull request requires it. A required check that has not reported is not listed: Daymux finds it by comparing. The list of required checks has three sources, depending on which of GitHub's two rule systems the repository uses. Two can be read by a reader, one by administrators only. Part A, section B.4.
- **GitHub.com, with a fine-grained token.** The documented route for reading checks is closed to it. If GraphQL is closed too, every pull request reads "Checks unknown". Only a hands-on check can tell.
- **GitLab: holds with another meaning of "required".** An optional failed check is a failed job marked "allowed to fail", after which the pipeline still succeeds, or any failure in a project that does not require its pipeline to succeed. "No checks on this repository" is a pull request with no pipeline. If the project requires one, the pull request cannot merge. Part B, section B.4.
- **GitLab: pipelines are visible according to my role.** Where my role does not show them, the answer is "Checks unknown".

### Open discussions

Decided: an open discussion is a review thread not resolved at the source, whoever wrote it. Comments outside threads do not change the pending step.

- **GitHub.com: holds.** Threads sit on lines of code. A general comment is not a thread. Part A, section B.5.
- **GitLab: holds, with a wider notion of thread.** A general comment becomes a thread once someone replies, and can then be open or resolved. A project can also resolve a thread by itself when a push changes its lines. Part B, section B.5.
- **Both say whether the repository requires discussions to be resolved before merging.**

### Change requested, then review asked again

Decided: a change request prevails even with no open discussion. Once I ask for review again, the pull request waits for the reviewer. If the request is withdrawn or turns into an approval, Daymux re-evaluates.

- **GitHub.com: holds, by reading two facts together.** Camille's latest review requests changes, and Camille was requested again later. The change request blocks the merge only where the repository requires reviews. Part A, section B.6.
- **GitLab from 16.9: holds, and more simply.** After I ask again, Camille's state is "awaiting review". Before 16.9 the state does not exist. On the Free plan a change request never blocks the merge on the platform, so Daymux is stricter than GitLab there, as decided. Part B, section B.6.
- **"Review again", when I am the reviewer.** At GitHub.com I am requested again and my earlier review is there: readable. At GitLab I am back to "awaiting review" and no field says I reviewed before. Only my earlier comments on the pull request, or what Daymux remembers, tell "Review again" from "Review".

### Stacked pull requests

Decided: only the bottom of a stack can be mergeable. A stacked pull request that is otherwise mergeable waits for the one below and takes no home line.

- **GitHub.com, a stack declared to GitHub: does not hold.** GitHub merges a pull request together with all those below it, provided each meets the rules of the stack's base: "You cannot merge a mid-stack pull request in isolation, the pull requests below it will always merge with it." The second pull request of a stack can therefore be merged now, and doing so merges two. After a merge, the next one moves to the bottom by itself. Only GitHub's newest merge interface can merge a stacked pull request. Part A, section B.8.
- **GitHub.com, a chain of branches not declared as a stack: holds.** Daymux infers the chain from branch names.
- **GitLab: holds.** The stack is readable from 19.1 for pull requests by the same author, and inferred from branch names otherwise. Nothing on the platform stops me from merging the upper one into the lower one's branch: waiting for the one below is Daymux's reading. When the lower one merges and its branch is deleted as part of that merge, GitLab retargets up to four pull requests. Part B, section B.8.

### Auto-merge and merge queue

Decided: "Will merge on its own". A new failure brings the pull request back to me. A merge queue stays on the platform.

- **GitHub.com: holds.** Leaving the queue and losing auto-merge are dated events that carry a reason. One trap: the newest merge interface puts the pull request in the queue by default when the branch has one. Daymux has to ask for a direct merge, or not offer the merge there. Part A, sections B.9 and C.1.
- **GitLab: holds.** GitLab cancels auto-merge when new commits arrive. Merge trains are Premium and Ultimate. Where a project enforces its train (from 19.3), a direct merge is refused. Part B, sections B.9 and C.1.

### What a line shows

Decided: for a review, the author and the size of the change in files and lines.

- **Both: holds.** At GitLab the lines come from GraphQL only. Part A, section B.10. Part B, section B.10.

### When a state was reached

Decided: "Mergeable since 10:00" if the source gives the time, otherwise "Seen mergeable at 10:00". Among the lines waiting on me, the one that has waited longest comes first.

- **No platform gives the time a pull request became mergeable.** The line always reads "Seen mergeable at".
- **The order by wait has a source time for some pending steps only.** Dated at the source: a review requested (at GitLab the first request only, a renewed one is dated by the to-do list), a change request at GitHub.com, a failed check, an open discussion. Not dated: a conflict, a branch to update, a blocked merge, a review to ask for, and a change request at GitLab. For those the only time is the moment Daymux first saw the state, which can be hours late when Daymux was not running. The decision does not say which time counts then. Part A, section B.11. Part B, section B.11.

### Merging from Daymux

Decided: where write access is granted, a confirmation shows the repository, the title, the repository's default merge method and any failed optional check. Daymux rechecks the state at that instant and refuses, with the reason, if it changed. Another merge method or a merge queue stays on the platform.

- **The default merge method, at GitHub.com: does not hold.** No value means "the default method of this repository". What can be read is which of the three methods the repository allows, which a branch rule allows, and one value described as "The last used merge method by the viewer or the default for the repository". Left without a method, one interface makes a merge commit and the newest one applies a "default" that the documentation does not describe. Part A, section C.1.
- **The default merge method, at GitLab: holds.** The project has one method and the caller cannot choose another. Squashing follows what the pull request says, within the project's rule. Where the project requires an up-to-date branch, the pull request must be rebased first, which is the decided "branch to update". Part B, section C.1.
- **The recheck: holds at both.** Daymux names the version it read and the platform refuses if the branch moved. Both also apply the repository's rules at merge time. GitLab and GitHub's older interfaces answer only that the pull request cannot merge, so the reason shown comes from Daymux reading the state again. GitHub's newest interface returns a message.
- **One caution at GitHub.com.** Under the older of its two rule systems, the rules do not bind repository administrators by default. For an administrator the platform may accept a merge that Daymux should refuse, so Daymux's own check is the one that counts. This is inferred. Part A, section C.1.
- **Write access.** At GitHub.com, the permission to merge is the permission to push code. At GitLab, it is the full write scope, or a merge-only permission from 19.2.

### Approving from Daymux

Decided: approving without comment needs a connection, the right to approve, and confirmation that the version I read is still the current one. Otherwise Daymux says new commits arrived and does not approve.

- **GitLab: holds exactly.** The approval names the version, and GitLab refuses when the latest commit or the changes moved. Part B, section C.2.
- **GitLab, two limits.** Where a project demands re-authentication to approve, an approval through an application needs my GitLab password, and "always fails" where single sign-on is forced. Approving then stays on the platform. And the documentation marked this interface as Premium until 19.1.
- **GitHub.com: holds with a weaker guarantee.** The approval can name the version. Nothing documented says GitHub refuses when that version is no longer the latest. Daymux compares just before sending. A commit pushed in between is not caught by GitHub, and the approval then stays attached to the version I read. Whether it still counts depends on the repository's rules on stale approvals. Part A, section C.2.
- **Both: an author cannot approve their own pull request.** At GitLab that is the default and a setting on paid plans.

## Consequences for the order of stages

1. **Reading pending steps can come first at all three, with read access.** Nothing that is read needs write access.
2. **At GitHub.com, read access and write access are one grant unless an owner helps.** For a plain member of an organization, the credential that reads alone also writes. A stage "merging from Daymux" cannot then be opened by the grant. It is opened by a choice made in Daymux, or the reading stage states an owner's approval as a prerequisite for that organization.
3. **GitLab.com and a hosted GitLab are one piece of work with two sets of conditions.** The hosted instance adds its address, the way to sign in and a minimum version. Below 16.9 there is no change request state. Below 19.1 stacks are inferred. Below 19.2 no grant is limited to merging or to approving.
4. **Merging and approving are independent stages at both platforms.** Neither needs the other. Each has its own grant at GitLab from 19.2, and at GitHub.com with a fine-grained credential.
5. **Merging at GitHub.com has two things to settle first.** The newest merge interface merges everything below a stacked pull request, and uses the merge queue by default.
6. **"Merge blocked · reason unknown" and "Checks unknown" are common cases at GitHub.com.** The scenarios of the reading stage should treat them as such.
7. **"Seen at" times depend on how often Daymux asks.** The order of the home lines depends on them for part of the pending steps.
8. **Opening Daymux to other people brings organization approval back.** A sign-in to an application at GitHub.com needs each organization's approval for its plain members. A personal token avoids it and expires, within a year at GitLab.

Three rules cannot be applied as decided. They are gathered, with the smaller points, in [Where GitHub.com or GitLab cannot do what was decided for pull requests, what does Daymux do instead?](https://github.com/creolabshq/daymux/issues/34), which blocks the ordering of stages.

## What only a hands-on check can settle

Public documentation leaves these open. None can be checked without an account.

GitHub.com:

- Whether a fine-grained token reads checks through GraphQL.
- Whether a required check that has not reported appears as an item marked "expected".
- When the review decision is empty, and what it becomes after a review is asked again.
- Whether an approval naming an older version is accepted, and whether it counts toward required approvals.
- What "default" means as a merge method in the newest merge interface, and what the older REST one does when no method is named.
- Whether the rules a reader obtains for a branch include those of the older rule system.
- Whether merging a pull request that changes workflow files needs a further permission.
- Whether a sign-in to an OAuth application can read notifications.
- Whether the sign-in meant for devices without a browser suits a phone app.

GitLab:

- Whether approving through the interface works on the Free plan, or on the Community Edition, before 19.2.
- The reason returned when a project requires a pipeline and none exists.
- Whether a list can return an outdated reason after a pipeline or an approval changed.
- The reviewer's state after a renewed request on versions older than the current one.
- Whether a GitLab.com group can restrict which applications its members sign in to.
- Whether the sign-in meant for devices without a browser gives a token that renews.
- Whether a hosted instance can be reached from outside its organization's network.

Each part ends with its full list of unverified points.

---

## Part A. GitHub.com: full findings

Research date: 2026-12-18. Scope: GitHub.com (not GHES). Primary sources only, fetched unauthenticated the same day: docs.github.com, the public GraphQL schema file, the official OpenAPI description (`github/rest-api-description`), github.blog/changelog. No token was used and no account data was read.

Conventions:

- Every claim is followed by its source and a verbatim quote. Sources are reference links, listed at the end.
- "Schema" means a line of [`schema.docs.graphql`][schema]. "OpenAPI" means [`api.github.com.json`][openapi] (`info.version` 1.1.4).
- "FG PAT" = fine-grained personal access token. "UAT" = GitHub App user access token.
- The public schema file can lag the GraphQL changelog by a few days (the 2026-12-15 changelog entry "Field planningStatus was added to object type PullRequest" is not yet in the downloaded file). Nothing below depends on that field.

---

### A. Access a person can grant alone

#### A.0 Rules that apply to every credential

- A token never exceeds the person's own access. [Managing PATs][pat]: "A token has the same capabilities to access resources and perform actions on those resources that the owner of the token has, and is further limited by any scopes or permissions granted to the token. A token cannot grant additional access capabilities to a user."
- Public pull request data is readable without any permission. [REST pulls][rest-pulls], "List pull requests": "This endpoint can be used without authentication or the aforementioned permissions if only public resources are requested." Unauthenticated limit: [REST rate limits][rest-rate] "The primary rate limit for unauthenticated requests is 60 requests per hour."
- All user credentials share one budget. [REST rate limits][rest-rate]: "You can use a personal access token to make API requests. Additionally, you can authorize a GitHub App or OAuth app, which can then make API requests on your behalf. All of these requests count towards your personal rate limit of 5,000 requests per hour."

#### A.1 OAuth app

**Scopes.** [Scopes for OAuth apps][scopes]:

| Scope | Quote |
| --- | --- |
| (no scope) | "Grants read-only access to public information (including user profile info, repository info, and gists)" |
| `repo` | "Grants full access to public and private repositories including read and write access to code, commit statuses, repository invitations, collaborators, deployment statuses, and repository webhooks." |
| `public_repo` | "Limits access to public repositories. That includes read/write access to code, commit statuses, repository projects, collaborators, and deployment statuses for public repositories and organizations." |
| `repo:status` | "Grants read/write access to commit statuses in public and private repositories." |
| `notifications` | "read access to a user's notifications ... mark as read access to threads ..." |
| `workflow` | "Grants the ability to add and update GitHub Actions workflow files." |

**No read-only scope for private repositories: `repo` is all-or-nothing.**
- [Authorizing OAuth apps (user guide)][oauth-user]: "Currently, you can't scope source code access to read-only."
- [Differences between GitHub Apps and OAuth apps][diff]: "OAuth apps need to request the `repo` scope to get access to issues, pull requests, or anything owned by the repository." and "OAuth apps can't use granular permissions."

**(i) Own repositories.** `repo` gives read and write on all of them. [diff]: "An *authorized* OAuth app has access to all of the user's or organization owner's accessible resources."

**(ii) Organization repositories.** Decided by the organization's OAuth app access restrictions. [About OAuth app access restrictions][oauth-restrict]:
- Default: "When you create a new organization, OAuth app access restrictions are enabled by default. Organization owners can disable OAuth app access restrictions at any time."
- Effect: "When OAuth app access restrictions are enabled, organization members and outside collaborators cannot authorize OAuth app access to organization resources. Users can request owner approval for OAuth apps they'd like to use".
- For an unapproved app: "**API access** to private organization resources is not available for unapproved OAuth apps. In addition, there are no privileged create, update, or delete actions on public organization resources."
- Without restrictions: "When an organization has not set up OAuth app access restrictions, any OAuth app authorized by an organization member can also access the organization's private resources."
- Owners can also turn off the request path. [Limiting app access requests][limit-req]: "You can control if members or outside collaborators are able to request unapproved apps for your organization." GA on 2026-01-12, [changelog][cl-app-requests]: "Disable app access requests: Prevent both members and outside collaborators from requesting any apps."
- A fixed list of GitHub-owned "privileged" apps (GitHub CLI, GitHub Desktop, GitHub for iOS/Android, ...) is exempt; third-party apps are not. [Privileged OAuth apps][oauth-priv]: "even if an organization owner has restricted access by OAuth apps to the organization's data, users can still authorize these apps".

**SAML SSO.** [About authentication with SSO][sso]: "You must have an active SSO session each time you authorize an OAuth app or GitHub App in order to access an organization that uses or enforces SSO. If you do not have an active session for an organization that requires SSO when you sign into the app, the app will be unable to access that organization."

**(iii) Public repositories of others.** No scope = read. `public_repo` = read/write within what the person may do there (quotes in the table above).

**Flows for desktop and mobile.** [Authorizing OAuth apps (developer guide)][oauth-dev]:
- Two flows: "web application flow: Used to authorize users for standard OAuth apps that run in the browser. (The implicit grant type is not supported.)" and "device flow: Used for headless apps, such as CLI tools."
- Device flow is opt-in per app: "Before you can use the device flow to authorize and identify users, you must first enable it in your app's settings." It needs no secret: "The `client_secret` is not needed for the device flow."
- Web flow token exchange lists `client_secret` as "Required". PKCE is supported and optional ([changelog 2025-07-14][cl-pkce]: "GitHub is not requiring PKCE for any authentication flow at this time, as GitHub does not distinguish between public and confidential clients.").
- Desktop loopback: "The optional `redirect_uri` parameter can also be used for loopback URLs, which is useful for native applications running on a desktop computer."
- The docs name CLI tools and desktop apps. They say nothing specific about mobile apps (see Unverified).

**Token lifetime (changed in 2026).** [oauth-dev]: "Starting January 5, 2027, newly registered GitHub Apps and OAuth apps on GitHub.com will only support expiring user access tokens. The access token expires after eight hours, and the refresh token expires after six months without use." Introduced as opt-in for OAuth apps on 2026-08-14 ([changelog][cl-oauth-refresh]); requirement announced 2026-12-04 ([changelog][cl-expiring]).

#### A.2 GitHub App with user access tokens

**What a user token is limited to.** [Authenticating on behalf of a user][app-user]:
- "The app can only access resources that the user has access to."
- "The app can only access resources that it has permission to access. If your app does not have the `Issues` permission, it cannot create or read issues for the user, even if the user has access to the repository."
- "The app can only access resources in an account where it is installed. If your app is only installed on a user's personal account, it cannot access resources in an organization that the user is a member of unless the app is also installed on that organization."

So yes: the app must be installed on the organization (and on the repository, if "Only select repositories" was chosen) before a user token sees its private repositories. Authorization alone gives public read only: [app-user] "An app does not need to be installed in order for a user to authorize the app." and [Choosing permissions][app-perms] "they do have implicit permissions to read public resources when acting on behalf of a user."

**Who may install.** [Installing a GitHub App from a third party][app-install]:
- "Anyone can install GitHub Apps on their personal account."
- "Organization owners can install GitHub Apps on their organization."
- "Repository admins can install GitHub Apps in the organization that owns the repository if the app does not request any organization permissions or the "Repository administration" permission. When doing so, they can only install the app with access to the repositories that they administer."
- "Organization owners can restrict GitHub App installation by repository admins." (GA 2025-12-01, [changelog][cl-block-admins]: "When the setting is enabled, only organization owners will be able to install GitHub Apps on organization repositories.")
- A plain member can only ask: "Organization members and outside collaborators that cannot install an app on the organization can still select the organization during the install process. Instead of installing the app, GitHub will send a notification to the organization owner to request the organization owner to install the app."
- Since 2026-10-13 a repository admin may add their repositories to an existing organization installation even if the app has organization permissions ([changelog][cl-app-least]).

**What an organization can do to block it.** Not install it, restrict installation to owners, disable requests. OAuth app restrictions do not apply: [diff] "GitHub Apps aren't subject to organization application policies. A GitHub App only has access to the repositories an organization owner has granted."

**Read-only fine-grained permissions exist.** [Permissions required for GitHub Apps][app-perm-table] has separate repository permissions "Pull requests", "Contents", "Checks", "Commit statuses", "Metadata", "Actions", each with `read` rows usable by "UAT, IAT". Example row: "`GET /repos/{owner}/{repo}/commits/{ref}/check-runs` | read | UAT, IAT". [diff]: "GitHub Apps can request separate access to issues and pull requests without accessing the actual contents of the repository."

**Endpoints available to a user access token.** [Endpoints available for GitHub App user access tokens][uat-endpoints] lists the pulls, reviews, review-requests, stacks, checks, commit statuses, `GET /search/issues`, `GET /repos/{owner}/{repo}/rules/branches/{branch}` and both merge endpoints. It lists no `/notifications` endpoint. `GET /user/installations` tells which installations the user can reach ([OpenAPI][openapi]: "Lists installations of your GitHub App that the authenticated user has explicit permission (`:read`, `:write`, or `:admin`) to access.").

**GraphQL.** Works with a user token, but required permissions are not documented per field. [app-perms]: "For GraphQL requests, you should test your app to ensure that it has the required permissions for the GraphQL queries and mutations that you want to make."

**Flows.** [Generating a user access token][uat-gen]: "If your app is headless or does not have access to a browser, you should use the device flow to generate a user access token. For example, CLI tools, simple Raspberry Pis, and desktop applications should use the device flow." Device flow must be enabled in the app settings. The web flow requires `client_secret`. Tokens: "By default, the user access token expires after 8 hours." The `scope` parameter is unused except `offline_access`.

**SAML SSO.** Same as OAuth apps ([sso] quote above). [SAML and GitHub Apps][saml-apps]: "The SSO credential authorization is tied to the specific sign-in session with the app. If you plan to sign in to the app again on another device or after your SSO sessions expire, you will need to start new SSO sessions before you sign in".

#### A.3 Fine-grained personal access token

**Shape.** [pat]: "Each token is limited to access resources owned by a single user or organization." / "Each token can be further limited to only access specific repositories for that user or organization." / "Tokens always include read-only access to all public repositories on GitHub." / "There is a limit of 50 fine-grained personal access tokens you can create."

**Organization policy and its defaults.** [PAT policy][pat-policy]:
- Allowed by default: "By default, both Personal access tokens (classic) and fine-grained personal access tokens are enabled."
- Approval required by default: "**Require administrator approval:** An organization owner must approve each fine-grained personal access token that can access the organization. Fine-grained personal access tokens created by organization owners will not need approval. This is the default value."
- While pending ([pat]): "your token will be marked as `pending` until it is reviewed by an organization administrator. Your token will only be able to read public resources until it is approved. If you are an owner of the organization, your request is automatically approved."
- If the organization blocks them ([pat]): "Organizations that you are a member of will not appear if the organization has blocked the use of fine-grained personal access tokens."
- Lifetime ([pat-policy]): "For fine-grained personal access tokens, the default maximum lifetime policy for organizations requires tokens to expire within 366 days."
- These defaults date from general availability, 2025-03-18 ([changelog][cl-fgpat-ga]): "fine-grained PATs are now enabled by default for all organizations on GitHub ... The PAT approval flow is also enabled by default".

**Known gaps.** [pat], "Fine-grained personal access tokens limitations":
- "Using fine-grained personal access token to contribute to public repos where the user is not a member."
- "Using fine-grained personal access token to contribute to repositories where the user is an outside or repository collaborator."
- "Using fine-grained personal access token to access multiple organizations at once."
- "Using fine-grained personal access token to call the Checks API."

**Which endpoints work.** [Endpoints available for FG PATs][fgpat-endpoints] and the per-endpoint notes in the REST reference:

| Endpoint | FG PAT | Permission (quote from the endpoint page) |
| --- | --- | --- |
| `GET /repos/{owner}/{repo}/pulls`, reviews, requested_reviewers, files, commits | yes | "Pull requests" repository permissions (read) |
| `GET /repos/{owner}/{repo}/pulls/{pull_number}` | yes | "at least one of ... "Pull requests" repository permissions (read) "Contents" repository permissions (read)" |
| `POST .../pulls/{pull_number}/reviews` | yes | "Pull requests" repository permissions (write) |
| `PUT .../pulls/{pull_number}/merge`, `PUT .../merge-async`, `GET .../merge-async/{uuid}` | yes | "Contents" repository permissions (write) |
| `GET /search/issues` | yes | "The fine-grained token does not require any permissions." |
| `GET .../commits/{ref}/status`, `/statuses` | yes | "Commit statuses" repository permissions (read) |
| `GET .../rules/branches/{branch}` | yes | "Metadata" repository permissions (read) |
| `GET .../branches/{branch}/protection` | yes | "Administration" repository permissions (read) |
| `GET /repos/{owner}/{repo}/stacks` | yes | "Pull requests" repository permissions (read) |
| `GET .../commits/{ref}/check-runs`, `GET .../check-runs/{id}` | **no** | [REST check runs][rest-checks]: "This endpoint works with the following fine-grained token types:" followed by only "GitHub App user access tokens" and "GitHub App installation access tokens". FG PAT is absent, and [fgpat-endpoints] has no `checks` section. |
| `GET /notifications` | **no** | [REST notifications][rest-notif]: "These endpoints only support authentication using a personal access token (classic)." |

**GraphQL works.** [Forming calls with GraphQL][gql-calls]: "For example, select the "issues:read" permission to read all of the issues in the repositories your token has access to." and "If your token does not have the required scopes or permissions to access a resource, the API will return an error message that states the scopes or permissions your token needs." Required permissions per GraphQL field are not listed anywhere.

**SSO.** [REST authentication][rest-auth]: "Fine-grained personal access tokens are authorized during token creation, before access to the organization is granted."

#### A.4 Classic personal access token

- Same scopes as OAuth apps ([rest-auth]: "For general guidance about what scopes to choose, see Scopes for OAuth apps"). No read-only scope for private repositories.
- Reach: [pat] "it will grant access to all repositories within the organizations that you have access to, as well as all personal repositories in your personal account."
- Organization policy: [pat-policy] "**Restrict access via personal access tokens:** Personal access tokens (classic) or fine-grained personal access tokens cannot access resources owned by the organization." Default is allowed (quote in A.3). No approval step: "Unless the organization has restricted access by personal access tokens (classic), any personal access token (classic) can access organization resources without prior approval."
- SSO: [Authorizing a PAT for SSO][pat-sso] "You must authorize your personal access token (classic) after creation before the token can access an organization that uses SAML single sign-on (SSO)." The person does it alone once they have a linked identity. Unauthorised use: [rest-auth] "you may receive a `404 Not Found` or a `403 Forbidden` error. If you receive a `403 Forbidden` error, the `X-GitHub-SSO` header will include a URL that you can follow to authorize your token."
- Only credential type that covers three cases ([pat]): "Only personal access tokens (classic) have write access for public repositories that are not owned by you or an organization that you are not a member of." / "Outside collaborators can only use personal access tokens (classic) to access organization repositories that they are a collaborator on." / "A few REST API endpoints are only available with a personal access tokens (classic)."

#### A.5 Conclusion

"Alone" = no organization owner or admin action. Read and write differ only by scope or permission, never by who must approve.

| Credential | Own repositories | Organization repositories (plain member) | Public repositories of others |
| --- | --- | --- | --- |
| OAuth app | Read: only with `repo`, which is also write. Write: `repo`. Alone: yes. | Alone only if the organization has disabled OAuth app access restrictions (they are on by default for new organizations) or already approved the app. SAML orgs need an active SSO session at sign-in. | Read: no scope. Write (approve, comment; merge if the person has write): `public_repo`. |
| GitHub App UAT | Alone: yes, the person installs the app on their own account. Read-only possible (Pull requests/Contents/Checks/Commit statuses read). Write needs Contents write (merge) and Pull requests write (approve). | Not alone, unless the app is already installed there or the person is an organization owner, or a repository admin installing an app without organization permissions while the owner restriction is off. | Read: yes (implicit). Write: no, unless the app is installed on that account. |
| Fine-grained PAT | Alone: yes. Read-only possible. Write: Contents write (merge), Pull requests write (approve). No Checks API. | Not alone by default: owner approval is the default policy. Alone only if the organization chose "Do not require administrator approval" or the person is an owner. Not for outside collaborators. One token per organization. | Read: yes. Write: no. |
| Classic PAT | Alone: yes, with `repo` (read and write together). | Alone: yes by default, unless the organization restricted classic PATs. SAML orgs: the person authorizes the token themselves. | Read: any token. Write: `public_repo`. |

- Read alone on personal repositories: all four. Truly read-only: GitHub App UAT and FG PAT only.
- Write (merge, approve) alone on personal repositories: all four.
- Read or write alone on organization repositories: classic PAT (default policy); OAuth app only where restrictions are off or the app is approved; FG PAT only where approval is not required; GitHub App UAT only where the app is installed.

---

### B. What can be read

GraphQL permission requirements per field are not documented (A.2, A.3). REST permissions below come from the endpoint pages. For OAuth and classic tokens the documented requirement is `repo` on private repositories ([diff]: "For access to pull requests, labels, and milestones | Pull requests | `repo` scope.").

#### B.1 Open pull requests authored by the account, across repositories

- **REST search.** `GET /search/issues?q=is:pr is:open author:@me`. Qualifiers: [Searching issues and pull requests][search-q] "`is:pr` ... matches pull requests", "`is:open`", "**author:@me** matches issues and pull requests you have authored."
  - Limits ([REST search][rest-search]): "the GitHub REST API provides **up to 1,000 results for each search**"; "This method returns up to 100 results per page."; "For authenticated requests, you can make up to 30 requests per minute for all search endpoints except for the Search code endpoint."; queries may not be "longer than 256 characters" or have "more than five `AND`, `OR`, or `NOT` operators".
  - Large accounts ([search-q]): "If you have access to pull requests in more than 10,000 repositories, you will need to limit your search to a specific organization, personal account, or repository to see results."
  - Private and organization repositories are covered as far as the token reaches: "`is:private` ... matches issues and pull requests ... in private repositories you can access." Combined with A.0, a FG PAT sees one resource owner, a UAT sees installed accounts only (inference from A.2/A.3 quotes, not stated on the search page).
  - GitHub App user tokens ([rest-search]): "Requests that don't include the `is:issue` or `is:pull-request` qualifier will receive an HTTP `422 Unprocessable Entity` response."
  - Response is an issue shape. [OpenAPI][openapi] `issue-search-result-item` has `draft`, `state`, `updated_at`, `pull_request{merged_at,url,html_url,...}`. It has no head/base, mergeability, reviewers or size.
- **GraphQL search.** Schema: `search(query: String!, type: SearchType!, ...)` "Perform a search across resources, returning a maximum of 1,000 results." `SearchResultItem` union includes `PullRequest`, so all fields of B.3 to B.11 can be selected in the same query.
- **GraphQL `viewer.pullRequests`.** Schema: `pullRequests(after, baseRefName, before, first, headRefName, labels, last, orderBy, states): PullRequestConnection!` "A list of pull requests associated with this user." It takes `states: [OPEN]`. No documented 1,000 cap. The description says "associated", not "authored" (see Unverified).
- **REST without search.** `GET /issues?filter=created&state=open`. [OpenAPI][openapi]: "List issues assigned to the authenticated user across all visible repositories including owned repositories, member repositories, and organization repositories. You can use the `filter` query parameter to fetch issues that are not necessarily assigned to you." `filter`: "`created` means issues created by you." Returns issues and pull requests mixed ("You can identify pull requests by the `pull_request` key"). FG tokens: "The fine-grained token does not require any permissions." A `pulls` query parameter exists with no description.
- `GET /repos/{owner}/{repo}/pulls` has no author filter (parameters: `state`, `head`, `base`, `sort`, `direction`).

#### B.2 Review requests addressed to the account by name

- **Search.** [search-q]:
  - "`user-review-requested:@me` ... matches pull requests that you have directly been asked to review."
  - "`review-requested:USERNAME` ... matches pull requests where a specific person is requested for review. Requested reviewers are no longer listed in the search results after they review a pull request. If the requested person is on a team that is requested for review, then review requests for that team will also appear in the search results."
  - "`team-review-requested-user:USERNAME` ... matches pull requests that have review requests from any team that a specific person is a member of. Review requests directed at the user specifically are not included."
  - "`review-involves:USERNAME` ... whether they were asked to review directly, are on a team that was asked, or have already reviewed."
- **GraphQL.** Schema: `PullRequest.reviewRequests: ReviewRequestConnection` "A list of review requests associated with the pull request." `ReviewRequest.requestedReviewer: RequestedReviewer` "The reviewer that is requested." with `union RequestedReviewer = Bot | EnterpriseTeam | Mannequin | Team | User`. A request by name is a `User` node equal to the viewer; a team request is a `Team` node. A bot request is visible as a `Bot` node.
  - Code owners: `ReviewRequest.asCodeOwner: Boolean!` "Whether this request was created for a code owner".
  - Shortcut: `PullRequest.viewerLatestReviewRequest: ReviewRequest` "The person who has requested the viewer for review on this pull request."
  - `ReviewRequest` has no timestamp. The time is on the timeline: `ReviewRequestedEvent.createdAt`, `ReviewRequestedEvent.requestedReviewer`, `ReviewRequestRemovedEvent`.
- **REST.** `GET /repos/{owner}/{repo}/pulls/{pull_number}/requested_reviewers` returns `users` and `teams` ([OpenAPI][openapi]: "Gets the users or teams whose review is requested for a pull request. Once a requested reviewer submits a review, they are no longer considered a requested reviewer."). Pull request objects carry `requested_reviewers` (items `simple-user`) and `requested_teams` (items `team-simple`), also in the list response. No bot or code-owner marker in REST.
- **Notifications** cannot tell the two apart: [rest-notif] `review_requested`: "You, or a team you're a member of, were requested to review a pull request."

#### B.3 Can the account merge now

**`mergeable`** (conflicts only). Schema: `mergeable: MergeableState!` "Whether or not the pull request can be merged based on the existence of merge conflicts." Values: `CONFLICTING` "The pull request cannot be merged due to merge conflicts." / `MERGEABLE` "The pull request can be merged." / `UNKNOWN` "The mergeability of the pull request is still being calculated."
- REST `mergeable` is `true`, `false` or `null`. [rest-pulls]: "If the value is `null`, then GitHub has started a background job to compute the mergeability. After giving the job time to complete, resubmit the request."
- Computation changed on 2026-02-19 ([changelog][cl-test-merge]): "Test merge commits will only be generated when one of the following is true: Changes are pushed to the pull request branch. The merge base between the pull request and base branches changes. The current test merge commit is older than 12 hours."

**`mergeStateStatus`.** Schema: `mergeStateStatus: MergeStateStatus!` "Detailed information about the current pull request merge state status." Every value:

| Value | Description (verbatim) |
| --- | --- |
| `BEHIND` | "The head ref is out of date." |
| `BLOCKED` | "The merge is blocked." |
| `CLEAN` | "Mergeable and passing commit status." |
| `DIRTY` | "The merge commit cannot be cleanly created." |
| `DRAFT` | "The merge is blocked due to the pull request being a draft." Deprecated: "DRAFT state will be removed from this enum and `isDraft` should be used instead ... Removal on 2021-01-01 UTC." |
| `HAS_HOOKS` | "Mergeable with passing commit status and pre-receive hooks." |
| `UNKNOWN` | "The state cannot currently be determined." |
| `UNSTABLE` | "Mergeable with non-passing commit status." |

- Not a preview field any more. The schema declares `directive @preview(toggledBy: String!)` but applies it to no field, type or enum, and `https://docs.github.com/en/graphql/overview/schema-previews` now answers `301` to `/en/graphql`. No changelog entry dating the graduation was found.
- **REST `mergeable_state` is not documented.** [OpenAPI][openapi] `pull-request.mergeable_state`: `{"type": "string", "example": "clean"}`. No description, no enum. It exists only on the single pull request response.

**Viewer capabilities (GraphQL only).** Schema:
- `viewerCanMergeAsAdmin: Boolean!` "Indicates whether the viewer can bypass branch protections and merge the pull request immediately".
- `viewerCanUpdateBranch: Boolean!` "Whether or not the viewer can update the head ref of this PR, by merging or rebasing the base ref. If the head ref is up to date or unable to be updated by this user, this will return false."
- `viewerCanEnableAutoMerge(includeStack: Boolean = false): Boolean!` "Whether or not the viewer can enable auto-merge".
- `Repository.viewerPermission: RepositoryPermission` "The users permission level on the repository. Will return null if authenticated as an GitHub App." Values `ADMIN`, `MAINTAIN`, `WRITE`, `TRIAGE`, `MODERATE`, `READ`. Merging needs write: [Pull request merges][pr-merges] "To merge pull requests, you must have write permissions in the repository." REST equivalent: `permissions{admin,maintain,push,triage,pull}` on `GET /repos/{owner}/{repo}`.
- There is no `viewerCanMerge` field (schema searched for `viewerCanMerge`, `canMerge`, `isMergeable`: only `viewerCanMergeAsAdmin`).

**`reviewDecision`.** Schema: `reviewDecision: PullRequestReviewDecision` (nullable) "The current status of this pull request with respect to code review." Values: `APPROVED` "The pull request has received an approving review." / `CHANGES_REQUESTED` "Changes have been requested on the pull request." / `REVIEW_REQUIRED` "A review is required before the pull request can be merged." When it is `null` is not documented.

**Rules a reader can see.**
- Schema `Ref.refUpdateRule: RefUpdateRule` "Branch protection rules that are viewable by non-admins". Type description: "Branch protection rules that are enforced on the viewer." Fields: `requiredApprovingReviewCount`, `requiredStatusCheckContexts` ("List of required status check contexts that must pass for commits to be accepted to matching branches."), `requiresCodeOwnerReviews`, `requiresConversationResolution`, `requiresLinearHistory`, `requiresSignatures`, `viewerCanPush` ("Can the viewer push to the branch"), `viewerAllowedToDismissReviews` ("Is the viewer allowed to dismiss reviews."), `allowsDeletions`, `allowsForcePushes`, `blocksCreations`, `pattern`.
- Rulesets. [About rulesets][rulesets]: "Anyone with read access to a repository can view its active rulesets." REST `GET /repos/{owner}/{repo}/rules/branches/{branch}` ([OpenAPI][openapi]): "Returns all active rules that apply to the specified branch. ... All active rules that apply will be returned, regardless of the level at which they are configured (e.g. repository or organization). Rules in rulesets with "evaluate" or "disabled" enforcement statuses are not returned." Permission: ""Metadata" repository permissions (read)". Rule types returned include `pull_request` (`required_approving_review_count`, `dismiss_stale_reviews_on_push`, `require_code_owner_review`, `require_last_push_approval`, `required_review_thread_resolution`, `allowed_merge_methods`), `required_status_checks` (`required_status_checks[]`, `strict_required_status_checks_policy`), `merge_queue`, `required_linear_history`, `required_signatures`, `required_deployments`, `code_scanning`, `code_quality`, `code_coverage`. GraphQL: `Ref.rules` "A list of rules from active Repository and Organization rulesets that apply to this ref."
- That endpoint's description speaks only of rulesets. Classic branch protection is a separate system that layers with them ([rulesets]: "Rulesets and branch protection rules can both protect branches in a repository. They work alongside each other, and all applicable rules are enforced."). Whether the endpoint also returns classic protection rules is not stated.
- Classic protection via REST needs admin-level permission: `GET /repos/{owner}/{repo}/branches/{branch}/protection`: ""Administration" repository permissions (read)".
- Bypass. Classic: [About protected branches][protected] "By default, the restrictions of a branch protection rule don't apply to people with admin permissions to the repository or custom roles with the "bypass branch protections" permission." Schema `BranchProtectionRule.isAdminEnforced`, `bypassPullRequestAllowances`, `pushAllowances`. Rulesets: [OpenAPI][openapi] `repository-ruleset.current_user_can_bypass`: "The bypass type of the user making the API request for this ruleset. This field is only returned when querying the repository-level endpoint." (`always`, `pull_requests_only`, `never`, `exempt`); `bypass_actors`: "To prevent leaking sensitive information, the `bypass_actors` property is only returned if the user making the API request has write access to the ruleset."

**Key question: when GitHub says BLOCKED, can a read token learn why?**
- No field states the reason. `BLOCKED` is described only as "The merge is blocked." The schema has no field listing unmet merge requirements (searched: `mergeRequirement`, `unmet`, `blocker`, `mergeBlock`: no match besides an argument description). The OpenAPI description has no such path either (searched paths for `mergeab`, `requirement`, `merge-status`).
- The web UI gained a blocker summary on 2026-03-05 ([changelog][cl-merge-status]: "Click to open the details so you can quickly identify blockers, missing approvals"). That entry announces no API.
- A reader must rebuild the reason from separate facts: `isDraft`, `mergeable`, `mergeStateStatus` (`BEHIND`, `DIRTY`), `reviewDecision`, `statusCheckRollup` with `isRequired` (B.4), `reviewThreads.isResolved` against `requiresConversationResolution` (B.5), plus `refUpdateRule` and the rules endpoint.
- A failure message exists only after an attempt, which needs write: `PUT .../merge` answers `405` "Method Not Allowed if merge cannot be performed" (example body `{"message": "Pull Request is not mergeable"}`), and `GET .../merge-async/{uuid}` reports "failed: The request failed. The response includes a message describing the failure."

#### B.4 Checks

- Schema `PullRequest.statusCheckRollup: StatusCheckRollup` "Check and Status rollup information for the PR's head ref." `StatusCheckRollup.state: StatusState!` "The combined status for the commit." `contexts: StatusCheckRollupContextConnection!` "A list of status contexts and check runs for this commit." with `union StatusCheckRollupContext = CheckRun | StatusContext`. The connection also exposes `checkRunCount`, `checkRunCountsByState`, `statusContextCount`, `statusContextCountsByState`.
- `StatusState`: `ERROR` "Status is errored." / `EXPECTED` "Status is expected." / `FAILURE` "Status is failing." / `PENDING` "Status is pending." / `SUCCESS` "Status is successful."
- `CheckRun.status: CheckStatusState!`: `COMPLETED`, `IN_PROGRESS`, `PENDING`, `QUEUED`, `REQUESTED`, `WAITING`. `CheckRun.conclusion: CheckConclusionState`: `ACTION_REQUIRED`, `CANCELLED`, `FAILURE`, `NEUTRAL`, `SKIPPED`, `STALE`, `STARTUP_FAILURE`, `SUCCESS`, `TIMED_OUT`. Timestamps `startedAt`, `completedAt`.
- `StatusContext`: `context`, `state: StatusState!`, `createdAt`, `updatedAt`, `targetUrl`.
- Required flag on both: `isRequired(pullRequestId: ID, pullRequestNumber: Int): Boolean!` "Whether this is required to pass before merging for a specific pull request."
- What passes ([Troubleshooting required status checks][checks-trouble]): "Required checks must pass on the latest commit SHA. Checks from earlier commits don't satisfy the requirement." / "Successful check statuses are `success`, `skipped`, and `neutral`." / "If a check and a commit status have the same name, both must pass when that name is required."

**A required check that is expected and has not reported yet.**
- The concept is documented for the merge box only. [Status checks][status-ref]: "`expected` | The check run is waiting for a status to be reported." [checks-trouble]: "A required check can show as "Expected" and "Waiting for status to be reported" in the merge box" and, for a workflow skipped by path filter, "the pull request is blocked with "Waiting for status to be reported.""
- No API contract says such a check appears as an item. `StatusCheckRollupContext` has only `CheckRun | StatusContext`. `CheckStatusState` has no `EXPECTED`. REST check runs have `status` in `queued, in_progress, completed, waiting, requested, pending` ([OpenAPI][openapi]). `StatusState.EXPECTED` exists but its description is only "Status is expected."
- So the documented way is to compare the required list with what reported:
  - `RefUpdateRule.requiredStatusCheckContexts` (readable by non-admins, see B.3). Classic protection only.
  - Ruleset `required_status_checks[].context` and `integration_id` via `GET .../rules/branches/{branch}` (Metadata read) or `Ref.rules` with `RequiredStatusChecksParameters.requiredStatusChecks` ("Status checks that are required.").
  - `BranchProtectionRule.requiredStatusCheckContexts` / `requiredStatusChecks` (`RequiredStatusCheckDescription{app, context}`) and REST `.../protection/required_status_checks` (Administration read).
- Listing check runs can also mislead in the other direction ([checks-trouble]): "required status checks only evaluate the latest check suite for each workflow. If the check run is attached to an older workflow run ... the check run doesn't count toward the requirement. It can still appear as successful when you list check runs for the commit with the REST API."
- A required check may be tied to one app ([protected]: "If the status is set by any other person or integration, merging won't be allowed.").

**Permissions.**
- Checks REST API: GitHub App tokens with ""Checks" repository permissions (read)"; FG PAT not supported (A.3); OAuth and classic ([OpenAPI][openapi]): "OAuth app tokens and personal access tokens (classic) need the `repo` scope to use this endpoint on a private repository."
- Commit statuses: ""Commit statuses" repository permissions (read)" for FG PAT and GitHub Apps; "Users with pull access in a repository can access a combined view of commit statuses for a given ref."; classic and OAuth: `repo:status` or `repo`. REST combined `state` covers statuses only: "**pending** if there are no statuses or a context is `pending`".
- Whether a FG PAT can read `CheckRun` nodes through GraphQL `statusCheckRollup` is not documented (see Unverified).

#### B.5 Review threads and resolution

- GraphQL only. Schema `PullRequest.reviewThreads: PullRequestReviewThreadConnection!` "The list of all review threads for this pull request." Fields: `isResolved: Boolean!` "Whether this thread has been resolved"; `isOutdated: Boolean!` "Indicates whether this thread was outdated by newer changes."; `isCollapsed`; `resolvedBy: User` "The user who resolved this thread"; `viewerCanResolve: Boolean!` "Whether or not the viewer can resolve this thread"; `viewerCanUnresolve`; `viewerCanReply`; `resolutionReason`; `path`, `line`. No resolution timestamp.
- **Not in REST at all.** The OpenAPI description has no thread or resolve path for pull requests, and `pull-request-review-comment` has no resolution property (all schemas searched for `resolv`).
- Who can resolve. [Commenting on a pull request][commenting]: "You can resolve a conversation in a pull request if you opened the pull request or if you have write access to the repository where the pull request was opened." Mutations `resolveReviewThread`, `unresolveReviewThread`.
- When it blocks: `RefUpdateRule.requiresConversationResolution` "Are conversations required to be resolved before merging."; ruleset `required_review_thread_resolution` "All conversations on code must be resolved before a pull request can be merged."

#### B.6 Outstanding change request, and whether review was asked again

- Schema: `latestOpinionatedReviews(writersOnly: Boolean = false)` "A list of latest reviews per user associated with the pull request." (`writersOnly`: "Only return reviews from user who have write access to the repository"). `latestReviews` "A list of latest reviews per user associated with the pull request that are not also pending review." `viewerLatestReview` "The latest review given from the viewer."
- `PullRequestReview`: `state` (`APPROVED` "A review allowing the pull request to merge." / `CHANGES_REQUESTED` "A review blocking the pull request from merging." / `COMMENTED` / `DISMISSED` "A review that has been dismissed." / `PENDING`), `submittedAt`, `commit` ("Identifies the commit associated with this pull request review."), `authorCanPushToRepository`, `onBehalfOf` (teams).
- REST: `GET .../pulls/{pull_number}/reviews` ("The list of reviews returns in chronological order.") with `state`, `submitted_at`, `commit_id`, `user`. "Latest per user" must be computed by the client.
- When a change request blocks. [Approving with required reviews][approve]: "The **Request changes** option is purely informational and will not prevent merging unless a ruleset or classic branch protection rule is configured with the "require a pull request" option. If configured and a collaborator with `admin`, `owner`, or `write` access to the repository submits a review requesting changes, the pull request cannot be merged until the same collaborator submits another review approving the changes in the pull request."
- Dismissal. [Dismissing a review][dismiss]: "Dismissing a review changes the status of the review to a review comment." Timeline: `ReviewDismissedEvent{createdAt, previousReviewState, dismissalMessage, review, pullRequestCommit}` (`pullRequestCommit`: "Identifies the commit which caused the review to become stale.").
- Asking again. [Requesting a review][request-review]: "After someone reviews your pull request and you make changes, you can request another review from the same reviewer." REST `POST .../requested_reviewers/rerequest` ("Rerequests reviews for a pull request from a given set of users and/or teams."); GraphQL `rerequestReviews` (schema change dated 2026-10-05 in the [GraphQL changelog][gql-cl]).
- **What the data shows after a re-request, as far as documented.** The reviewer is a requested reviewer again, because a submitted review removes the request ([OpenAPI][openapi]: "Once a requested reviewer submits a review, they are no longer considered a requested reviewer.", and [search-q]: "Requested reviewers are no longer listed in the search results after they review a pull request."). A new `ReviewRequestedEvent` carries the time. No source says the earlier `CHANGES_REQUESTED` review changes state: only a new review by "the same collaborator" or a dismissal clears it (quotes above). So "changes requested and review asked again" reads as: latest review by Camille is `CHANGES_REQUESTED` and Camille is also present in `reviewRequests`, with `ReviewRequestedEvent.createdAt` later than the review's `submittedAt`. The effect on `reviewDecision` is not documented.

#### B.7 Draft

- GraphQL `isDraft: Boolean!` "Identifies if the pull request is a draft." REST `draft` "Indicates whether or not the pull request is a draft." (list, single and search responses).
- [Merging a pull request][merging]: "You can't merge a draft pull request."
- Search: "`draft:true` ... matches draft pull requests."
- Timestamps: `ReadyForReviewEvent.createdAt`, `ConvertToDraftEvent.createdAt`.

#### B.8 Stacked pull requests

**First-class and generally available.**
- Public preview 2026-07-30 ([changelog][cl-stack-preview]). GA 2026-10-06 ([changelog][cl-stack-ga]): "GitHub stacked pull requests are now generally available." and "Stacked pull requests are available on all github.com plans and will be included in an upcoming GitHub Enterprise Server release."
- CLI: `gh extension install github/gh-stack` ([cl-stack-preview]). "GitHub CLI is not required." ([Stacked PRs reference][stack-ref]).
- Definition ([About stacked PRs][stack-about]): "Stacked pull requests are two or more pull requests in the same repository, where: The first, or bottom, pull request targets the stack's trunk ... Each subsequent pull request targets the branch of the pull request below it." Limit: "Cross-fork stacks are not supported."

**The API exposes the stack.** [stack-about]: "**Webhooks** include a `stack` object in `pull_request` event payloads" / "**The REST API** reads a pull request's stack membership and provides endpoints to list, create, extend, and dissolve stacks." / "**The GraphQL API** exposes read-only `stack` fields on a pull request".
- GraphQL (schema; added 2026-07-22 per [gql-cl]): `PullRequest.stack: PullRequestStack` "The stack this Pull Request belongs to, or null if it is not part of a stack"; `PullRequest.stackEntry: PullRequestStackEntry` "The stack entry for this Pull Request, or null if it is not part of a stack". `PullRequestStack{baseRefName, number, size, entries}`. `PullRequestStackEntry.position: Int!` "This entry's position in the stack, where 1 is the closest to the base branch, 2 is stacked on top of 1, etc." Timeline `AddedToStackEvent`, `RemovedFromStackEvent` (2026-10-05).
- REST: pull request objects (single and list) have `stack` ([OpenAPI][openapi] `pull-request-stack`: `base{ref,sha}`, `size`, `position` "The one-based position of this pull request within the stack, where 1 is the bottom of the stack.", `id`, `number`; nullable). [REST stacks][rest-stacks]: `GET /repos/{owner}/{repo}/stacks` ("Lists pull request stacks in a repository."; `pull_request` filter: "Filter to the stack containing this repository pull request number."), `GET .../stacks/{stack_number}`, `POST .../stacks`, `.../add`, `.../unstack`. Read permission: ""Pull requests" repository permissions (read)". Available to FG PATs and UATs.

**Stack is membership, not just branch shape.** A chain of branches is a stack only once linked ([Use other tools][stack-tools]: "`gh stack link` ... pushes the branches, creates a pull request for each one with the correct base, and links them as a stack on GitHub."). For an unlinked chain `stack` is null and the relation must be inferred. The linking rule is the same relation ([rest-stacks]: "Each pull request's base ref must match the previous pull request's head ref."), i.e. `baseRefName` of the upper pull request equals `headRefName` of another open pull request in the same repository.

**Consequences for "can merge now".** [stack-ref]:
- "Every pull request in a stack is evaluated against rules for the **base of the stack** — typically `main` — regardless of which branch it directly targets."
- Merge requirements: "The pull request meets every branch protection requirement for the stack base ... **All pull requests below it** in the stack also meet those requirements. The stack has a **fully linear history** between its branches."
- [Merging stacked PRs][stack-merge]: "You cannot merge a mid-stack pull request in isolation, the pull requests below it will always merge with it."

**What happens to the upper pull request when the lower one merges.**
- Linked stack ([stack-merge]): "After the merge, the next unmerged pull request is automatically rebased to target the stack base directly, so it moves to the bottom and is ready to review and merge." GA note ([cl-stack-ga]): "When a stack's base branch is deleted, GitHub automatically retargets the stack instead of closing its bottom pull request."
- Unlinked chain ([merging], rule dating from [2020-05-19][cl-retarget]): "If you delete a head branch after its pull request has been merged, GitHub checks for any open pull requests in the same repository that specify the deleted branch as their base branch. GitHub automatically updates any such pull requests, changing their base branch to the merged pull request's base branch." Timeline evidence: `AutomaticBaseChangeSucceededEvent{oldBase, newBase, createdAt}`, `BaseRefChangedEvent`, `BaseRefDeletedEvent`. If the branch is not deleted, nothing is documented to change.

#### B.9 Auto-merge and merge queue

- Schema `PullRequest.autoMergeRequest(includeStack: Boolean = false): AutoMergeRequest` "Returns the auto-merge request object if one exists for this pull request." Fields: `enabledAt` "When was this auto-merge request was enabled.", `enabledBy`, `mergeMethod` ("If a merge queue is required by the base branch, this value will be set by the merge queue when merging."), `commitHeadline`, `commitBody`, `authorEmail`. REST: `auto_merge{enabled_by, merge_method, commit_title, commit_message}` on list and single responses, no timestamp.
- Repository switch: `Repository.autoMergeAllowed` "Whether or not Auto-merge can be enabled on pull requests in this repository." Auto-merge can vanish ([Auto-merge][automerge]): "Auto-merge is disabled if someone without write permissions pushes new changes to the head branch or switches the base branch." Timeline `AutoMergeEnabledEvent`, `AutoMergeDisabledEvent{reason, reasonCode}`.
- Merge queue, GraphQL only: `isInMergeQueue: Boolean!` "Indicates whether the pull request is in a merge queue"; `isMergeQueueEnabled: Boolean!` "Indicates whether the pull request's base ref has a merge queue enabled."; `mergeQueueEntry: MergeQueueEntry` with `position: Int!` "The position of this entry in the queue", `state`, `enqueuedAt`, `enqueuer`, `estimatedTimeToMerge` "The estimated time in seconds until this entry will be merged", `jump`, `solo`.
- `MergeQueueEntryState`: `AWAITING_CHECKS` "The entry is currently waiting for checks to pass." / `LOCKED` "The entry is currently locked." / `MERGEABLE` "The entry is currently mergeable." / `QUEUED` "The entry is currently queued." / `UNMERGEABLE` "The entry is currently unmergeable."
- REST has no merge queue read endpoint (no path contains `queue` in the OpenAPI description). Search has "`is:queued` ... matches pull requests that are currently queued to merge." Removal reason: `RemovedFromMergeQueueEvent.reason` "The reason this pull request was removed from the queue."

#### B.10 Size of the change

- GraphQL: `additions: Int!` "The number of additions in this pull request.", `deletions: Int!`, `changedFiles: Int!` "The number of changed files in this pull request." They are fields of `PullRequest`, so they are selectable in any list or search query.
- REST: only on `GET /repos/{owner}/{repo}/pulls/{pull_number}`. [OpenAPI][openapi]: the `pull-request` schema has, and `pull-request-simple` (list responses) lacks, `additions`, `deletions`, `changed_files`, `commits`, `comments`, `review_comments`, `mergeable`, `mergeable_state`, `rebaseable`, `merged`, `merged_by`, `maintainer_can_modify`. Search results lack them too.

#### B.11 When a state was reached

Has a timestamp (schema fields):

| State | Field |
| --- | --- |
| Opened, last change, closed, merged | `PullRequest.createdAt`, `updatedAt`, `closedAt`, `mergedAt` |
| Review submitted | `PullRequestReview.submittedAt` (REST `submitted_at`) |
| Review dismissed | `ReviewDismissedEvent.createdAt` |
| Review requested / request removed | `ReviewRequestedEvent.createdAt`, `ReviewRequestRemovedEvent.createdAt` |
| Ready for review / back to draft | `ReadyForReviewEvent.createdAt`, `ConvertToDraftEvent.createdAt` |
| Check finished / status reported | `CheckRun.startedAt`, `CheckRun.completedAt`, `StatusContext.createdAt`, `updatedAt` |
| Auto-merge enabled / disabled | `AutoMergeRequest.enabledAt`, `AutoMergeEnabledEvent.createdAt`, `AutoMergeDisabledEvent.createdAt` |
| Entered / left the merge queue | `MergeQueueEntry.enqueuedAt`, `AddedToMergeQueueEvent.createdAt`, `RemovedFromMergeQueueEvent.createdAt` |
| Force-push, base changed | `HeadRefForcePushedEvent.createdAt`, `BaseRefChangedEvent.createdAt`, `AutomaticBaseChangeSucceededEvent.createdAt` |
| Joined / left a stack | `AddedToStackEvent.createdAt`, `RemovedFromStackEvent.createdAt` |
| Commit | `Commit.committedDate`, `authoredDate` |

No timestamp:
- "Became mergeable": `mergeable`, `mergeStateStatus` and `reviewDecision` are plain values, and the `PullRequestTimelineItems` union has no mergeability event.
- Thread resolved: `PullRequestReviewThread` has `resolvedBy` but no time.
- Push time of a commit: `Commit.pushedDate` is deprecated ("`pushedDate` is no longer supported. Removal on 2023-07-01 UTC.").
- `StatusCheckRollup.state`: no time of its own; derive from its contexts.
- REST `auto_merge` and `requested_reviewers`: no time.

#### B.12 Keeping state fresh without webhooks

- Webhooks need admin. [Types of webhooks][webhooks]: "You must be a repository owner or have admin access in the repository to create and manage webhooks in a repository." / "You must be an organization owner to create and manage webhooks in an organization." A GitHub App's webhook reaches only where the app is installed ([diff]: "GitHub Apps can receive webhook events for all repositories and organizations the app can access.").
- REST budget: 5,000 requests per hour per user, shared by all of the person's tokens and apps (A.0). Secondary limits ([rest-rate]): "No more than 100 concurrent requests are allowed. This limit is shared across the REST API and GraphQL API." / "No more than 900 points per minute are allowed for REST API endpoints, and no more than 2,000 points per minute are allowed for the GraphQL API endpoint." Search: 30 requests per minute (B.1).
- GraphQL budget ([GraphQL limits][gql-rate]): "*For users*: 5,000 points per hour per user. This includes requests made with a personal access token as well as requests made by a GitHub App or OAuth app on behalf of a user that authorized the app." Cost: "Add up the number of requests needed to fulfill each unique connection in the call. ... Divide the number by **100** and round the result". Limits: "Values of `first` and `last` must be within 1-100." / "Individual calls cannot request more than 500,000 total nodes." / timeout "more than 10 seconds". Since 2025-09-01 a query can also return partial data ([changelog][cl-gql-limits]: "you may see more partial responses accompanied by errors indicating that resource limits were exceeded").
- Conditional requests, REST only ([Best practices][rest-best]): "Making a conditional request does not count against your primary rate limit if a `304` response is returned and the request was made while correctly authorized with an `Authorization` header." / "Conditional requests for unsafe methods, such as `POST`, `PUT`, `PATCH`, and `DELETE` are not supported". GraphQL calls are `POST` ([gql-calls]: "the HTTP verb is `POST`"), so they get no `304`. The same page advises: "If you page through a list, use a stable sort order. Some parameters, such as `sort=updated`, reorder the list whenever an item changes."
- Notifications API ([rest-notif]): "Notifications are optimized for polling with the `Last-Modified` header. If there are no new notifications, you will see a `304 Not Modified` response, leaving your current rate limit untouched. There is an `X-Poll-Interval` header that specifies how often (in seconds) you are allowed to poll."
  - Per credential: "These endpoints only support authentication using a personal access token (classic)." / "All calls to these endpoints require the `notifications` or `repo` scopes." FG PAT: not listed in [fgpat-endpoints]. GitHub App: not listed in [uat-endpoints], and OpenAPI `x-github.enabledForGitHubApps: false`. OAuth app tokens: the scope table defines `notifications` for OAuth apps, the notifications page names classic PATs only (see Unverified).
- **GitHub Event Streams (new, preview).** [Changelog 2026-11-17][cl-events]: "No public webhook endpoint is required". [Using GitHub Event Streams][events]:
  - "GitHub Event Streams is in public preview and subject to change." / "we are rolling out this feature on a wait list basis" / "For user tokens, we enable your user account." / "Event Streams is only available on GitHub.com."
  - Credentials: "use a user token (a personal access token, an OAuth token, or a GitHub App user access token) or a GitHub App installation access token." Permission: "the user or installation needs read access to the pull request you subscribe to."
  - Limits: "A subscription covers one pull request." / "Subscriptions expire 24 hours after they're created." / "Each user, app, and installation token can have up to 100 active subscriptions."
  - Events: `com.github.pull_request.check_suite.status.changed.v1`, `...head.changed.v1`, `...merge_conflict.v1`, `...review.submitted.v1`, `...state.changed.v1`. "Events currently tell you that something changed, not what changed." / "streams deliver events only while they're open, with no replay."
  - Not covered by any event type: review requested, thread resolved, auto-merge, merge queue, rule changes.

---

### C. What can be done

#### C.1 Merge with the repository's default method

**Three ways, one recommended.** GA on 2026-10-01 ([changelog][cl-async]): "The async merge API is now the recommended path for programmatically merging pull requests instead of the synchronous REST endpoint or GraphQL mutations. It's also the only merge API that supports stacked pull requests."

**Synchronous REST: `PUT /repos/{owner}/{repo}/pulls/{pull_number}/merge`** ([rest-pulls]):
- Note: "We recommend using the asynchronous merge API instead. This endpoint does not support stacked pull requests or merging with a merge queue."
- Body: `commit_title`, `commit_message`, `sha` ("SHA that pull request head must match to allow merge."), `merge_method` ("The merge method to use. Can be one of: `merge`, `squash`, `rebase`"). No default is documented for `merge_method`.
- Status codes: "**200** - if merge was successful" / "**403** - Forbidden" / "**404** - Resource not found" / "**405** - Method Not Allowed if merge cannot be performed" (example `{"message": "Pull Request is not mergeable"}`) / "**409** - Conflict if sha was provided and pull request head did not match" (example `{"message": "Head branch was modified. Review and try the merge again."}`) / "**422** - Validation failed, or the endpoint has been spammed."

**Asynchronous REST: `PUT .../pulls/{pull_number}/merge-async`** ([rest-pulls]):
- "Merges a pull request into the base branch in the background or adds it to a merge queue." / "This is the required API for merging stacked pull requests. For a stacked pull request, the operation includes all open downstack pull requests."
- `sha`: "If not provided, the current head of the PR at the time of the request will be used; if the PR is pushed in between the merge being requested and being executed, the merge will be cancelled."
- `merge_action`: "`direct_merge` merges the pull request directly without using a merge queue; `merge_queue` adds the pull request to a merge queue; `default` uses a merge queue if one is configured for the target branch, or merges directly otherwise. If omitted, defaults to `default`."
- `merge_method`: "The merge method to use for a direct merge. Only supported for direct merges." When omitted, the documented response example echoes `"merge_method": "default"` (response enum `default, merge, squash, rebase`). What `default` resolves to is not described.
- `bypass_rules`: "Whether to bypass repository rules that the authenticated actor is permitted to bypass." Default `false`.
- Codes: `202` accepted with a `uuid`; `200` "if the pull request was already merged, or is already in a merge queue"; `400` "if the pull request is not ready to be merged, e.g. because it is closed"; `409` "if there is an existing merge request already enqueued for this pull request".
- Result: `GET .../merge-async/{uuid}` gives `pending`, `merged` ("The response includes the merge commit OID."), `enqueued` ("does not mean the pull request has merged"), `failed` ("The response includes a message describing the failure."). "The result of an asynchronous merge request is retained for 24 hours".

**GraphQL `mergePullRequest`** (schema): "We recommend using the asynchronous merge REST API instead. This mutation does not support stacked pull requests." Input: `expectedHeadOid` "OID that the pull request head ref must match to allow merge; if omitted, no check is performed."; `mergeMethod: PullRequestMergeMethod = MERGE` "The merge method to use. If omitted, defaults to 'MERGE'"; `commitHeadline`, `commitBody`, `authorEmail`.

**Is there a readable "repository default merge method"?**
- Closest field, GraphQL only: `Repository.viewerDefaultMergeMethod: PullRequestMergeMethod!` "The last used merge method by the viewer or the default for the repository." It mixes the person's last choice with the repository default. There is no field holding only the repository default, and REST has none.
- What the repository allows: GraphQL `mergeCommitAllowed` "Whether or not PRs are merged with a merge commit on this repository.", `squashMergeAllowed`, `rebaseMergeAllowed`. REST `allow_merge_commit`, `allow_squash_merge`, `allow_rebase_merge` on `GET /repos/{owner}/{repo}`, with a visibility condition ([OpenAPI][openapi]): "To view merge-related settings, you must have the `contents:read` and `contents:write` permissions."
- Branch-level restriction: ruleset `pull_request.parameters.allowed_merge_methods` "Array of allowed merge methods. Allowed values include `merge`, `squash`, and `rebase`." (GraphQL `PullRequestParameters.allowedMergeMethods`), readable through the rules endpoint (Metadata read). It is enforced on API merges ([changelog 2025-03-24][cl-merge-method]: "choose what merge methods are allowed on the targeted branches when merging pull requests from the user interface or APIs") and can make merging impossible ([Available rules][rules-avail]: "if the repository has disabled a merge method and the ruleset required a different method, the merge will be blocked").
- Queue method: `MergeQueueConfiguration.mergeMethod` "The merge method to use for this queue."; ruleset `merge_queue.parameters.merge_method`.
- Prose default of the web UI ([Merge methods][merge-methods]): "The default merge method creates a merge commit."

**Branch that requires a merge queue.**
- Sync endpoint: does not support it (quote above). Async endpoint: `merge_action` `default` or `merge_queue`.
- GraphQL `enqueuePullRequest` "Add a pull request to the merge queue." with `expectedHeadOid`, `jump`. [Merge queue guide][mq]: "To add a pull request to the queue only if it can be added immediately, without enabling auto-merge, use the `enqueuePullRequest` GraphQL mutation. If the pull request can't be added, the mutation returns an error that explains why."
- Who: [Managing a merge queue][mq-manage] "Once a pull request has passed all required branch protection checks, a user with write access to the repository can add the pull request to the queue."

**Are rules re-evaluated on the server at merge time?** Yes, as far as documented.
- Async: "Branch protection rules and repository rules are not run at this stage, only basic pull request state checks are performed." They run in the background and a refusal comes back as `failed` with a message. Rules are bypassed only on request (`bypass_rules`, default `false`).
- Sync: `405` "if merge cannot be performed".
- Rules bind merges in general ([protected]): "After enabling required status checks, all required status checks must pass before collaborators can merge changes into the protected branch."
- Admin exception for classic protection ([protected]): "By default, the restrictions of a branch protection rule don't apply to people with admin permissions to the repository". Inference, not stated for the API: with an admin's token a classic-protected merge may succeed while a requirement is unmet, unless "Do not allow bypassing the above settings" is on ("You can enable this setting to apply the restrictions to admins and roles with the "bypass branch protections" permission, too.").

**Minimum permission.**
- The person: write access ([pr-merges] quote in B.3).
- FG PAT and GitHub App (all three merge endpoints): ""Contents" repository permissions (write)". Pull requests write is not required to merge. In [the FG PAT permission table][fgpat-perms] the merge row has no additional permission ("`PUT /repos/{owner}/{repo}/pulls/{pull_number}/merge` | write | PAT | ✗").
- OAuth and classic: `repo` (private) or `public_repo` (public); no narrower scope exists (A.1).
- `.github/workflows`: the "Workflows" permission is documented for contents, git refs and releases endpoints only ([fgpat-perms] rows `PUT /repos/{owner}/{repo}/contents/{path}`, `PATCH /repos/{owner}/{repo}/git/refs/{ref}`, ...). The merge endpoints are not listed under it, and their pages do not mention the `workflow` scope (see Unverified).

#### C.2 Approve a known version without comment

**REST `POST /repos/{owner}/{repo}/pulls/{pull_number}/reviews`** ([REST reviews][rest-reviews]):
- `event`: "`APPROVE`, `REQUEST_CHANGES`, or `COMMENT`. By leaving this blank, you set the review action state to `PENDING`".
- `body`: "**Required** when using `REQUEST_CHANGES` or `COMMENT` for the `event` parameter." So it is optional for `APPROVE`. The request body as a whole is optional.
- `commit_id`: "The SHA of the commit that needs a review. Not using the latest commit SHA may render your review comment outdated if a subsequent commit modifies the line you specify as the `position`. Defaults to the most recent commit in the pull request when you do not specify a value."
  - The description treats a non-latest SHA as accepted ("may render your review comment outdated"). It documents no refusal. The response carries `commit_id`: "A commit SHA for the review."
  - Whether an approval recorded against an older commit counts toward merge requirements is not stated on the endpoint page (see Unverified).
- Codes: `200`, `403`, `422`.

**GraphQL `addPullRequestReview`** (schema `AddPullRequestReviewInput`): `event: PullRequestReviewEvent` (`APPROVE` "Submit feedback and approve merging these changes."), `commitOID: GitObjectID` "The commit OID the review pertains to.", `body: String` (optional), `pullRequestId: ID!`.

**Own pull request.** [approve]: "Pull request authors cannot approve their own pull requests."

**Who may approve, and whose approval counts.** [PR reviews reference][reviews-ref]: "Anyone with read access can review and comment on proposed changes". Required approvals ([protected]): "You can require approving reviews from people with write permissions in the repository or from a designated code owner." `PullRequestReview.authorCanPushToRepository` tells which is which.

**Minimum permission.** FG PAT and GitHub App: ""Pull requests" repository permissions (write)". OAuth and classic: `repo` or `public_repo`.

**Stale approvals.**
- Dismiss stale approvals ([protected]): "GitHub records the state of the diff at the point when a pull request is approved. ... If the diff changes from this state (for example, because a contributor pushes new changes to the pull request branch or clicks **Update branch**, or because a related pull request is merged into the target branch), the approving review is dismissed as stale, and the pull request cannot be merged until someone approves the work again." Also: "approving reviews will be dismissed as stale if the merge base introduces new changes after the review was submitted."
- Last push approval ([protected]): "you can require that the most recent reviewable push must be approved by someone other than the person who pushed it." / "with this option, "stale" reviews are not dismissed, and the pull request remains approved as long as someone other than the person who made the most recent changes approves it. Users who have already reviewed a pull request can reapprove after the most recent push to meet this requirement."
- Where a reader sees these settings: ruleset rule `pull_request.parameters.dismiss_stale_reviews_on_push` and `require_last_push_approval` (rules endpoint, Metadata read; GraphQL `PullRequestParameters`). For classic protection, `RefUpdateRule` does not expose them; `BranchProtectionRule.dismissesStaleReviews` and `requireLastPushApproval` do.
- Stacks ([stack-ref]): "Rebasing a stack doesn't count as a new, reviewable commit if the diff does not change. Approvals are retained in this situation, even when the **Dismiss stale pull request approvals when new commits are pushed** rule is enabled."

---

### Gaps and differences that matter

1. **The reason behind `BLOCKED` is unreadable.** No REST or GraphQL field lists unmet merge requirements. The web UI shows them (2026-03-05); the API gives one enum value.
2. **A required check that has not reported is not a documented API item.** It must be derived from the required-contexts list, and that list has three sources with different access: `refUpdateRule` (reader, classic protection), rules endpoint (reader, rulesets), branch protection (admin).
3. **REST cannot answer several questions at all:** review thread resolution, merge queue entry and position, `mergeStateStatus` (only the undocumented `mergeable_state`), `viewerCan*` capabilities, `reviewDecision`, `isRequired`.
4. **REST list responses are thin:** no size, no mergeability. One call per pull request is needed, or GraphQL.
5. **Fine-grained PATs cannot use the Checks REST API or the Notifications API**, are limited to one resource owner, need owner approval by default in organizations, and do not work for outside collaborators or for writing to other people's public repositories.
6. **OAuth apps and classic PATs have no read-only access to private repositories.** `repo` grants write.
7. **A GitHub App user token sees an organization only where the app is installed**, which a plain member cannot do alone.
8. **Notifications API is documented for classic PATs only**, and its `review_requested` reason does not distinguish a request by name from a team request.
9. **Merging changed in 2026.** The async merge API (GA 2026-10-01) is recommended and is the only API for stacks and for choosing queue versus direct merge. The sync endpoint and `mergePullRequest` do not support stacks; the sync endpoint does not support merge queues.
10. **No readable repository-only default merge method.** `viewerDefaultMergeMethod` blends the person's last choice. GraphQL `mergePullRequest` defaults to `MERGE`, the async API to an undescribed `default`, the sync REST endpoint documents no default.
11. **Stacks are first-class since 2026** (`stack` on REST and GraphQL), and a stacked pull request's rules come from the stack base, not from its own base branch. Unlinked branch chains still need inference.
12. **Several states have no timestamp:** became mergeable, thread resolved, review decision changed.
13. **REST version drift.** [Changelog 2026-03-12][cl-api-version]: "requests that don't include the `X-GitHub-Api-Version` header will continue to default to `2022-11-28`". Version `2026-03-10` removes `merge_commit_sha` from pull request responses ([Breaking changes][rest-breaking]: "The `merge_commit_sha` property is removed from pull request payloads across all endpoints that return pull request objects.") and the singular `assignee`.
14. **User tokens of new apps expire.** Apps registered from 2027-01-05 get 8-hour user tokens with 6-month refresh tokens only.
15. **Polling alternative exists but is gated.** Event Streams needs no admin and no public endpoint, yet is a wait-listed preview, one pull request per subscription, 100 subscriptions, 24-hour expiry.

---

### Unverified

Claims for which no primary source was found. What was searched is stated.

1. **When `reviewDecision` is `null`.** Schema description is only "The current status of this pull request with respect to code review." Searched the schema and the pull request review pages. Presumably null when no review is required and none was submitted; not documented.
2. **Whether `statusCheckRollup.contexts` returns a placeholder item for a required check that has not reported**, and what produces `StatusState.EXPECTED`. Searched the schema, [status-ref], [checks-trouble]. Only the merge box wording is documented.
3. **Whether `GET /repos/{owner}/{repo}/rules/branches/{branch}` includes classic branch protection rules.** The description mentions rulesets at repository or organization level only. Not stated either way.
4. **Who can read `BranchProtectionRule` and `Repository.branchProtectionRules` through GraphQL.** The schema says `refUpdateRule` is "viewable by non-admins", which implies the full rule is admin-only, but no line says so. The REST counterpart needs "Administration" (read).
5. **Whether `GET /repos/{owner}/{repo}/branches/{branch}` returns the `protection` object (with `required_status_checks.contexts`) to non-admin readers.** The response schema contains it and the endpoint needs only Contents read; the access rule for that sub-object is not described.
6. **GraphQL permission requirements per field for FG PATs and GitHub App tokens**, in particular whether a FG PAT (no Checks permission exists for it) can read `CheckRun` nodes via `statusCheckRollup`. Docs say only "you should test your app". Not testable here (no authenticated calls).
7. **Whether OAuth app user tokens can call the Notifications API.** [scopes] defines a `notifications` scope for OAuth apps; [rest-notif] says the endpoints "only support authentication using a personal access token (classic)". The two pages conflict.
8. **Whether merging a pull request that changes `.github/workflows` needs the `workflow` scope or the "Workflows" permission.** Searched the merge endpoint pages, both permission tables and the docs search index. Not mentioned for merge endpoints.
9. **What `merge_method: default` means in the async merge API** (repository default, viewer's last method, or `merge`). The value appears only in the response enum and one example.
10. **Default of `merge_method` on the synchronous REST merge endpoint.** The current reference and OpenAPI give none.
11. **Whether an `APPROVE` review created with a `commit_id` that is not the current head is accepted, and whether it then counts toward required approvals.** The parameter description implies acceptance; the interaction with stale-approval rules is not described for that case.
12. **Exact effect of a re-request on `reviewDecision` and on the earlier `CHANGES_REQUESTED` review.** Documented pieces are in B.6; the combined behaviour is an inference.
13. **`viewer.pullRequests` returns only authored pull requests.** Description: "A list of pull requests associated with this user."
14. **Difference between `latestOpinionatedReviews` and `latestReviews`.** "Opinionated" is not defined in the schema.
15. **`Repository.viewerPermission` under a GitHub App user access token.** "Will return null if authenticated as an GitHub App" does not say whether user tokens are included.
16. **Device flow for mobile apps.** Docs name "headless apps, such as CLI tools" and, for GitHub Apps, "desktop applications". Nothing addresses mobile; the web flow requires `client_secret` and GitHub "does not distinguish between public and confidential clients".
17. **Visibility of GraphQL `mergeCommitAllowed`, `squashMergeAllowed`, `rebaseMergeAllowed` to read-only users.** REST states a `contents:read` and `contents:write` condition; the schema states none.
18. **Date when `mergeStateStatus` left preview.** Only the current state is evidenced (no `@preview` use in the schema, previews page redirected).
19. **The `pulls` query parameter of `GET /issues`.** Present in OpenAPI with no description.
20. **Search coverage per credential.** That a FG PAT search returns private results for its single resource owner only, and a UAT search for installed accounts only, follows from A.2 and A.3 but is not stated on the search pages.
21. **What the "Merge queues" fine-grained permission gates.** It is selectable for FG PATs ([pat] table: "`merge_queues` | Merge queues | `read`, `write`") but no REST endpoint is listed under it, and GraphQL requirements are undocumented.

---

## Part B. GitLab: full findings

Research date: 2026-12-18. Scope: GitLab.com and GitLab Self-Managed (any tier, any version), using only access one person can grant for their own account.

### Method and conventions

- **Sources.** Only GitLab primary sources, fetched without any token:
  - The `doc/` tree of `gitlab-org/gitlab` at `master` (downloaded 2026-12-18). It is the source of `docs.gitlab.com`; `doc/<path>.md` is published at `https://docs.gitlab.com/<path>/`. History notes in this snapshot go up to GitLab 19.8, so it describes unreleased behaviour too.
  - Archived per-version docs at `https://archives.docs.gitlab.com/<version>/` (16.0 to 19.5 are served; 15.x and 19.6+ return 403). URL pattern: `/<v>/ee/api/<page>.html` for older versions (confirmed for 16.0 and 17.0), `/<v>/api/<page>/` for newer ones (confirmed for 17.9, 18.0, 18.11, 19.0, 19.5).
  - A few source files of `gitlab-org/gitlab` at `master` (`lib/api/merge_requests.rb`, `lib/api/protected_branches.rb`, `lib/api/merge_request_approvals.rb`, `ee/lib/ee/api/merge_request_approvals.rb`, `app/services/merge_requests/request_review_service.rb`), plus `lib/api/merge_request_approvals.rb` at tags `v13.9.0-ee` and `v16.0.0-ee`. Source observations are labelled as such; they describe one revision, not every version.
  - The GitLab 16.9 release post.
- **"Introduced in"** is quoted from a history note. **"First documented in"** means the value first appears in the archived docs of that version and the page carries no history note for it. It is an upper bound for the docs, not proof of the release that shipped it. For the REST merge requests page every minor from 16.0 to 19.5 was checked. For the GraphQL reference only these versions were sampled: 16.0, 16.3, 16.6, 16.8, 16.9, 16.10, 16.11, 17.0, 17.2, 17.4, 17.6, 17.9, 17.11, 18.0, 18.3, 18.6, 18.9, 18.11, 19.0, 19.1, 19.2, 19.3, 19.5.
- **"≤16.0"** means present in the oldest archived version (16.0); the real introduction is earlier and was not dated.
- Tier and offering come from the details block of the current page. "All tiers, all offerings" means Free, Premium, Ultimate on GitLab.com, Self-Managed, Dedicated. A tier label can differ in older docs: this was checked and found for the approvals API (B.6, C.2); for the status checks, merge trains, dependencies, to-do, discussions, merge requests and protected branches pages the labels were spot-checked in the 16.9, 17.6 and 18.6 archives and match today's.
- Examples use fictional data (Camille, "Fix the sign-up redirect").

---

### A. Access a person can grant alone

#### A.1 Personal access token (PAT)

**Reach.** A PAT acts as the user across everything the user can access. All tiers, all offerings.
Source: https://docs.gitlab.com/security/tokens/access_token_scopes/
> "A personal access token can access all groups and projects available to the user."

**Legacy scopes relevant to merge requests.** Same source:
> "`api` | Personal, group, project | Grants complete read and write access to the API for the token's scope."
> "`read_api` | Personal, group, project | Grants read access to the API for the token's scope."

The scope table lists `api`, `read_api`, `read_repository`, `write_repository`, `read_registry`, `write_registry`, `self_rotate`, `read_virtual_registry`, `write_virtual_registry`, `create_runner`, `manage_runner`, `ai_features`, `k8s_proxy`, `admin_mode`, `read_service_ping`, `sudo`, `read_user`. **No legacy scope sits between `read_api` and `api`**: merging and approving need `api`.
Source: https://docs.gitlab.com/api/rest/authentication/
> "For example, most endpoints accept the `read_api` scope only for `GET` and `HEAD` requests."
> "If the access token is valid but lacks the scope an endpoint requires, GitLab returns an `insufficient_scope` error with a status code of `403`."

GraphQL: https://docs.gitlab.com/api/graphql/#token-scopes
> "`read_api` | Grants read access to the API. Sufficient for queries." / "`api` | Grants read and write access to the API. Required by mutations."

**Fine-grained PATs exist and cover merge requests.** All tiers, all offerings. Beta in 18.10, GA in 19.2.
Source: https://docs.gitlab.com/auth/tokens/fine_grained_access_tokens/
> "Introduced as a beta in GitLab 18.10." / "Generally available in GitLab 19.2." / "Feature flag `granular_personal_access_tokens` removed in GitLab 19.6."
> "Every API request made with a fine-grained personal access token passes two checks. Both of the following must be true: The token has a permission for the operation, on the resource in the request path. You, as the token owner, can perform that operation."

The "Merge Request" resource has separate actions, so read, merge and approve can be granted independently, per project/group or for all memberships.
Source: https://docs.gitlab.com/auth/tokens/fine_grained_access_tokens_rest/#merge-request
> "Grants the ability to approve, create, delete, merge, read, subscribe, and update merge requests."
> "Approve | Project | `POST` | `/projects/:id/merge_requests/:merge_request_iid/approve`"
> "Merge | Project | `PUT` | `/projects/:id/merge_requests/:merge_request_iid/merge`"
> "Read | Project | `GET` | `/projects/:id/merge_requests/:merge_request_iid`"
> "Read | Project | `GET` | `/projects/:id/merge_requests/:merge_request_iid/approvals`"
> "Read | Project | `GET` | `/projects/:id/merge_requests/:merge_request_iid/reviewers`"
> "Read | Project | `GET` | `/projects/:id/merge_requests/:noteable_id/discussions`"
> "Read | Group | `GET` | `/groups/:id/merge_requests`" / "Read | User | `GET` | `/merge_requests`"
> "Update | Project | `PUT` | `/projects/:id/merge_requests/:merge_request_iid/rebase`"

Other resources are separate permissions (same page): `Read | User | GET /todos`, `Read | User | GET /user`, `Read | Project | GET /projects/:id/protected_branches` (resource "Protected Branch"), `Read | Project | GET /projects/:id/merge_requests/:merge_request_iid/status_checks`, `Read | Project | GET /projects/:id/merge_trains/merge_requests/:merge_request_iid`, `Add | Project | POST /projects/:id/merge_trains/merge_requests/:merge_request_iid`.

GraphQL coverage: https://docs.gitlab.com/auth/tokens/fine_grained_access_tokens_graphql/
> "Merge | Project | Mutation | `MergeRequestAccept`" / "Read | Project | Type | `MergeRequest`" / "Read | Project | Type | `MergeRequestApprovalState`" / "Read | User | Type | `CurrentUser`"

Failure mode of an under-scoped fine-grained token (fine_grained_access_tokens page):
> "REST API: GitLab returns `403 Forbidden` with the `insufficient_granular_scope` error." / "GraphQL API queries: the field returns `null` or an empty list, and GitLab does not return an error."
> "To call an operation that is not listed, use a legacy personal access token with the required scope."

**Expiry and lifetime.**
Source: https://docs.gitlab.com/user/profile/personal_access_tokens/#access-token-expiration
> "By default, new access tokens must have an expiry date. If an expiry date isn't explicitly set during token creation, an expiry date of 365 days from the current date is applied."
> "By default, the expiry date cannot be more than 365 days from today. On GitLab 17.6 and later, administrators can modify the maximum lifetime of access tokens."
> "The token expires at midnight UTC on that date."

- Requirement setting: all tiers, all offerings, introduced in 17.3, on by default, administrator only. https://docs.gitlab.com/administration/settings/account_and_limit_settings/#require-expiration-dates-for-new-access-tokens
  > "You can require all new access tokens to have an expiration date. This setting is turned on by default"
  > "If an administrator turns off this requirement, new tokens created without an expiry date never expire." (personal_access_tokens page)
- Maximum lifetime setting: **Ultimate; Self-Managed and Dedicated only**. https://docs.gitlab.com/administration/settings/account_and_limit_settings/#limit-the-lifetime-of-access-tokens
  > "can be set to any value greater than 0 and less than or equal to: 365 days by default. 400 days, if you enable the `buffered_token_expiration_limit` feature flag."
  > "After three hours, revokes old tokens with no expiration date or with a lifetime longer than the allowed lifetime."
  > "Changed the maximum allowable lifetime limit to an increased value of 400 days in GitLab 17.6 with a feature flag named `buffered_token_expiration_limit`. Disabled by default."
- Expiry signals to the user: email 7 days before, and 30/60 days before since 17.6 (GA 17.7); iCalendar feed at `/-/user_settings/personal_access_tokens.ics` (same page).

**What an owner or administrator can do to block a PAT.**

| Control | Who | Tier / offering / version | Effect (quote) |
|---|---|---|---|
| Disable access tokens | Instance administrator | Premium, Ultimate; Self-Managed, Dedicated; 17.3 | "API requests authenticated with personal access tokens are rejected." |
| Disable PATs for enterprise users | Owner of the group the enterprise user belongs to | Premium, Ultimate; GitLab.com; flag 16.11, GA 17.3 | "Stops the enterprise users from creating new personal access tokens." / "Disables the existing personal access tokens of the enterprise users." |
| Enforce fine-grained tokens, top-level group | Group Owner | Flags from 18.11 (`granular_personal_access_tokens_enforcement_saas`, disabled by default); "Top-level group enforcement made available on GitLab Self-Managed and GitLab Dedicated in GitLab 19.6. Feature flag `granular_personal_access_tokens_enforcement_saas` removed." | "blocks legacy personal access tokens from accessing those resources after the enforcement date. Users can still create legacy tokens" |
| Enforce fine-grained tokens, instance | Administrator | Self-Managed; GA 19.2 | "blocks users from creating or rotating legacy personal access tokens after the enforcement date ... Existing legacy tokens continue to work until they expire." |
| Maximum lifetime | Administrator | Ultimate; Self-Managed, Dedicated | Revokes longer-lived tokens after three hours (quote above) |
| IP address restriction | Group Owner (top-level) | Premium, Ultimate; all offerings | Applies to "The API." (see A.3) |

Sources: https://docs.gitlab.com/user/profile/personal_access_tokens/#disable-access-tokens , `#disable-personal-access-tokens-for-enterprise-users` , https://docs.gitlab.com/auth/tokens/fine_grained_access_tokens/#enforce-fine-grained-personal-access-tokens

Error returned to a legacy token under group enforcement (same page):
> "Access denied: This operation requires a fine-grained personal access token with the following project permissions: [Project: Read]."

**Other PAT facts.** A token can be prefilled by URL (`/-/user_settings/personal_access_tokens?name=...&scopes=api,read_user`). DPoP is an opt-in per-user setting behind flag `dpop_authentication` (17.10, disabled by default, "not ready for production use"); when the user enables it, "all API requests without a valid DPoP header return a `DpopValidationError` error".

#### A.2 OAuth 2.0 application

All tiers, all offerings. Source: https://docs.gitlab.com/api/oauth2/

**Flows.**
> "Authorization code with Proof Key for Code Exchange (PKCE): Most secure. Without PKCE, you'd have to include client secrets on mobile clients. This flow is recommended for both client and server apps."
> "Device Authorization Grant (GitLab 17.1 and later): Secure flow oriented toward devices without browser access."
> "The draft specification for OAuth 2.1 specifically omits both the Implicit grant and Resource Owner Password Credentials flows."

- **PKCE for public clients.**
  > "makes it possible to securely perform the OAuth exchange of client credentials for access tokens on public clients without requiring access to the _Client Secret_ at all."
  An application is public when `confidential` is false: "Non-confidential applications (such as native mobile apps and Single Page Apps) might expose client credentials. If unspecified, defaults to `true`." (https://docs.gitlab.com/api/user_applications/)
- **Device authorization grant.** The page contradicts itself on the version: the flow list says "GitLab 17.1 and later"; the history note says "Introduced in GitLab 17.2 with a feature flag named `oauth2_device_grant_flow`", "Enabled by default in 17.3", "Generally available in GitLab 17.9. Feature flag `oauth2_device_grant_flow` removed." Endpoint `POST /oauth/authorize_device`, then poll `POST /oauth/token` with `grant_type=urn:ietf:params:oauth:grant-type:device_code`; example `expires_in: 300`, `interval: 5`. The documented success response example contains `access_token`, `token_type`, `expires_in: 7200`, `scope`, `created_at` and **no `refresh_token`**.
- **Token lifetime and refresh.**
  > "All OAuth access tokens are valid for two hours after they are created. You can use the `refresh_token` parameter to refresh tokens." (https://docs.gitlab.com/api/rest/authentication/#oauth-20-tokens)
  > "Refresh tokens may be used even after the `access_token` itself expires. This request: Invalidates the existing `access_token` and `refresh_token`. Sends new tokens in the response."
  Self-Managed and Dedicated administrators can change the lifetime since 19.1: "The minimum value is 300 seconds (5 minutes). When unset, the default of 7200 seconds (2 hours) applies." (`oauth_access_token_expires_in`, https://docs.gitlab.com/administration/settings/account_and_limit_settings/#limit-the-lifetime-of-oauth-access-tokens)
- **CORS.** "Many `/oauth` endpoints support cross-origin resource sharing (CORS). The following endpoints also support CORS preflight requests: `/oauth/revoke`, `/oauth/token`, `/oauth/userinfo`".
- **Scopes.** https://docs.gitlab.com/integration/oauth_provider/#view-all-authorized-applications — the table lists `api` ("Grants complete read/write access to the API, including all groups and projects"), `read_api` ("Grants read access to the API, including all groups and projects"), `read_user`, `create_runner`, `manage_runner`, `k8s_proxy`, `read_repository`, `write_repository`, `read_registry`, `write_registry`, `read_virtual_registry`, `write_virtual_registry`, `read_observability`, `write_observability`, `ai_features`, `sudo`, `admin_mode`, `read_service_ping`, `openid`, `profile`, `email`. As with PATs, nothing narrower than `api` allows merging or approving.
- **Fine-grained OAuth permissions** exist only behind a disabled flag. Free+, GitLab.com and Self-Managed.
  > "Introduced in GitLab 19.6 with a feature flag named `granular_oauth_tokens`. Disabled by default." / "This feature is available for testing, but not ready for production use."
  > "Tokens from an application with fine-grained permissions have only the `granular` scope."
  For user-owned applications: "Introduced in GitLab 19.8 with a feature flag named `granular_oauth_tokens`. Disabled by default."

**Who can register and who can authorize.** https://docs.gitlab.com/integration/oauth_provider/
> "You can use GitLab as an OAuth 2 authentication identity provider by adding the following types of OAuth 2 application to an instance: User owned applications. Group owned applications. Instance-wide applications."
> "After adding an OAuth 2 application to an instance, you can use OAuth 2 to: Enable users to sign in to your application with their GitLab.com account."
> "Every user who uses the application authorizes it and receives their own token."
> "This page asks the user to approve the request from the app to access their account based on the scopes specified in `REQUESTED_SCOPES`." (oauth2 page)
> "At any time you can revoke any access by selecting **Revoke**."

- **GitLab.com.** The steps "Create a user-owned application" (avatar > Edit profile > Access > Applications) carry no tier or role prerequisite. No group-level or organization-level setting that restricts which OAuth applications a member may authorize is documented in `doc/user/group`, `doc/user/enterprise_user` or `doc/integration` (see Unverified).
- **Self-Managed.** Applications are per instance. An application registered on GitLab.com does not exist on another instance; the docs show this through the 19.6 "GitLab-provided applications" (Self-Managed, Dedicated):
  > "When you upgrade, GitLab creates instance-wide applications for the GitLab CLI (`glab`), the GitLab Workflow extension for VS Code, and the GitLab Duo plugin for JetBrains IDEs. The applications use the same client IDs as GitLab.com, so these tools can sign in to your instance without any user configuration."
  A regular user can register a user-owned application unless the administrator turns the setting off (all tiers; Self-Managed, Dedicated):
  > "The **User OAuth applications** setting controls whether users can register applications to use GitLab as an OAuth provider. This setting affects OAuth applications owned by users, but does not affect OAuth applications owned by groups." (https://docs.gitlab.com/administration/settings/account_and_limit_settings/#user-oauth-applications-setting)
  The settings API example shows `"user_oauth_applications": true`. Instance-wide applications need "Administrator access".
- **Dynamic client registration** exists, but is documented for MCP clients and yields the `mcp` scope, which cannot call the REST API.
  > "By default, MCP clients register themselves through OAuth dynamic client registration (DCR) with `POST /oauth/register`. GitLab limits registrations to 10 each hour for each IP address." (https://docs.gitlab.com/user/model_context_protocol/mcp_server/)
  > "A token with only the `mcp` scope cannot call the REST API endpoints behind MCP tools directly." / "`mcp` scope restricted to the GitLab MCP server in GitLab 19.7."
  > "By default, DCR is enabled." Administrators can turn it off with `dynamic_client_registration_enabled` (Self-Managed, Dedicated; the off switch was "Introduced in GitLab 19.3"). DCR itself shipped with the MCP server: flag `oauth_dynamic_client_registration` from 18.3 (experiment), removed in 18.6 (beta); the MCP server is GA since 19.5.

#### A.3 SSO and other reasons a valid user token fails on a group's projects

**SAML SSO for GitLab.com groups.** Premium, Ultimate; GitLab.com. https://docs.gitlab.com/user/group/saml_sso/#sso-enforcement
> "SSO enforcement does not apply to API requests. However, you can disable password and passkey authentication for enterprise users to prevent password-based API access."
> "An issue proposes to add SSO enforcement for API activity."
> "When the **Enforce SSO-only authentication for Git and Dependency Proxy activity for this group** option is enabled, any API endpoint that involves Git activity is under SSO enforcement. For example, creating or deleting a branch, commit, or tag."
> "Credentials that are not tied to regular users (for example, project and group access tokens, service accounts, and deploy keys) do not have the SSO check enforced."

OAuth authorization has an optional parameter for SAML groups (oauth2 page):
> "The `root_namespace_id` is the root namespace ID associated with the project. This optional parameter should be used when SAML SSO is configured for the associated group."

Enterprise users with password authentication disabled (17.4) keep API access through PATs unless PATs are disabled too:
> "A personal access token for the GitLab API and Git with HTTP Basic Authentication unless the group has disabled personal access tokens for enterprise users."

**IP address restriction.** Premium, Ultimate; all offerings; top-level group setting. https://docs.gitlab.com/user/group/access_and_permissions/#restrict-group-access-by-ip-address
> "This top-level group setting applies to: The GitLab UI, including subgroups, projects, and issues. ... The API."
> "IP restrictions apply to project and group access tokens, service accounts, deploy keys, and deploy tokens."
> "Users can always view the names and hierarchies of groups and projects." / "Users can sometimes view push, merge, issue, or comment events on their dashboard."

**Re-authentication to approve** blocks API approval (see C.2).

**Per-user DPoP**, **fine-grained enforcement**, **disabled PATs**: see A.1.

#### A.4 Reachability of a self-managed instance (what the docs say)

- Base path. https://docs.gitlab.com/api/rest/
  > "The root endpoint is the GitLab host name. The path must start with `/api/v4` (`v4` represents the API version)."
- GraphQL. https://docs.gitlab.com/api/graphql/ — "The GitLab GraphQL API endpoint is located at `/api/graphql`."
- OAuth endpoints. https://docs.gitlab.com/integration/oauth_provider/#configure-your-client-application
  > "Replace `gitlab.example.com` with `gitlab.com` or the URL of your GitLab instance." Authorization `https://gitlab.example.com/oauth/authorize`, token `/oauth/token`, discovery `/.well-known/openid-configuration`.
- A self-managed instance may live under a sub-path (Self-Managed, status Beta). https://docs.gitlab.com/install/relative_url/
  > "GitLab can also be installed under a relative URL, for example `https://example.com/gitlab`." / "There is no limit to how deeply nested the relative URL can be."
- CORS is documented only for `/oauth` endpoints (A.2). No CORS statement exists for `/api/v4` or `/api/graphql` in the REST, GraphQL or administration settings docs.
- A reverse proxy in front of the API must not decode URL-encoded path parameters: "If there's something in front of the API (for example, Apache), ensure that it doesn't decode the URL-encoded path parameters."
- No doc statement about network exposure of self-managed instances was found; nothing is asserted here.

#### A.5 Conclusion: what one person can grant alone

| Goal | GitLab.com | Self-Managed |
|---|---|---|
| **Read** | Legacy PAT with `read_api`. Fine-grained PAT with Read actions (19.2 GA). OAuth token with `read_api` from any registered application, authorized by the user on a consent page. | Legacy PAT with `read_api`. Fine-grained PAT (instance on 19.2+; beta in 18.10). OAuth token with `read_api`, but the application must exist on that instance: a user-owned application (if "User OAuth applications" is on) or one an administrator or group Owner created. |
| **Write (merge, approve)** | Legacy PAT with `api` (full read/write on everything the user can reach). Fine-grained PAT with Merge Request: Merge and/or Approve. OAuth token with `api`. | Same, with the same instance conditions. Fine-grained PAT needs 19.2+ (beta 18.10). |
| **Can be blocked by** | Group Owner: disable PATs for enterprise users (Premium/Ultimate), IP restriction (Premium/Ultimate), enforce fine-grained tokens (blocks legacy PATs on that group). Project/group: re-authentication to approve. | Administrator: disable access tokens (Premium/Ultimate, 17.3), maximum lifetime (Ultimate), enforce fine-grained tokens (19.2), turn off user OAuth applications, turn off DCR, shorten OAuth lifetime (19.1), admin-defined rate limits. Group Owner: IP restriction (Premium/Ultimate). |

A token never grants more than the user's own role: merging still needs permission on the target branch (C.1) and approving needs eligibility (C.2).

---

### B. What can be read

General read prerequisites.
- Scope: `read_api` (legacy) for REST `GET` and GraphQL queries (A.1).
- Role to view a merge request. https://docs.gitlab.com/user/permissions/#project-merge-requests — "View a merge request" is ticked for Guest and above, with this footnote:
  > "On GitLab Self-Managed, users with the Guest role are able to perform this action only on public and internal projects (not on private projects). ... Users with the Guest role on GitLab.com are only able to perform this action on public projects because internal visibility is not available."
- REST pagination: "`per_page` | Number of items to list per page (default: `20`, max: `100`)." GraphQL: "Maximum page size | 100 records (nodes) per page", "Maximum query complexity | 200 for unauthenticated requests and 250 for authenticated requests", "Request timeout | 30 seconds."

#### B.1 Open merge requests authored by the account

**REST.** `GET /merge_requests?scope=created_by_me&state=opened`. All tiers, all offerings. https://docs.gitlab.com/api/merge_requests/#list-merge-requests
> "List all merge requests accessible to the authenticated user. By default, returns only merge requests created by the current user. Use `scope=all` to retrieve all merge requests."
> "`scope` | Returns merge requests for the given scope: `created_by_me`, `assigned_to_me`, `reviews_for_me`, or `all`. ... Defaults to `created_by_me`."
> "`author_id` | Returns merge requests created by the given user `id`. Mutually exclusive with `author_username`. Combine with `scope=all` or `scope=assigned_to_me`."
> "`state` | Returns all merge requests (`all`) or just those that are `opened`, `closed`, `locked`, or `merged`. Defaults to `all`."

Useful filters on the same endpoint: `updated_after`, `updated_before`, `draft` (introduced 19.0; `wip` deprecated 19.0), `non_archived`, `order_by=updated_at`, `view=simple`. Group and project variants: `GET /groups/:id/merge_requests`, `GET /projects/:id/merge_requests`. Version: no history note for the endpoint or `scope`; present ≤16.0. Documented failures: `401`, `408 Request Timeout if the database query times out`, `422`, `429` when using `search`.

**GraphQL.** `currentUser { authoredMergeRequests(state: opened) }`. https://docs.gitlab.com/api/graphql/reference/objects/#currentuser
> "`authoredMergeRequests` | `MergeRequestConnection` | Merge requests authored by the user."
> Query root: "`currentUser` — Get information about current user. Returns: `CurrentUser`"

Arguments include `state`, `draft`, `projectPath`, `groupId`, `updatedAfter`, `reviewStates`, `includeAssigned`, `sort`. The `CurrentUser` type first appears in the sampled reference at 16.8 (absent in 16.6); `authoredMergeRequests` itself is ≤16.0 (on the user types). A root `mergeRequests` query exists only as an experiment: "Introduced as an experiment in GitLab 19.3 ... At least one filter must be provided."

**REST vs GraphQL.** The REST list response has no `user.can_merge`, `head_pipeline`, `changes_count` or `diverged_commits_count` (those are in the single-MR response only, B.3, B.4, B.10). GraphQL can return `userPermissions`, `headPipeline`, `diffStatsSummary`, `approvalsLeft`, `reviewers` per node in one query, within the complexity limit.

#### B.2 Review requests addressed to the account

**REST.** `GET /merge_requests?scope=reviews_for_me&state=opened`, or `scope=all&reviewer_username=camille`. Same page.
> "`reviews_for_me` returns merge requests where the current user is assigned as a reviewer."
> "`reviewer_id` | Returns merge requests which have the user as a reviewer with the given user `id`. `None` returns merge requests with no reviewers. `Any` returns merge requests with any reviewer. Mutually exclusive with `reviewer_username`."

Versions: `reviewer_id`/`reviewer_username` ≤16.0. `scope=reviews_for_me` has no history note and is **first documented in 18.4** (18.3 reads: "`created_by_me`, `assigned_to_me` or `all`"). Compare https://archives.docs.gitlab.com/18.3/api/merge_requests/ and https://archives.docs.gitlab.com/18.4/api/merge_requests/.

**GraphQL.** `currentUser { reviewRequestedMergeRequests(state: opened, reviewStates: [UNREVIEWED]) }`.
> "`reviewRequestedMergeRequests` | `MergeRequestConnection` | Merge requests assigned to the user for review."
> "`reviewStates` (`[MergeRequestReviewState!]`) — Reviewer states of the merge request."

`reviewRequestedMergeRequests` ≤16.0; `reviewStates` first sampled at 17.0; `assigneeOrReviewerMergeRequests` first sampled at 17.4.

**Are review requests addressed to a group or team?** No such object is documented. A reviewer is a user.
- https://docs.gitlab.com/user/project/merge_requests/#assignees-and-reviewers — "**Reviewer**: Reviews the changes and provides feedback. A reviewer can request changes or, if eligible, approve the merge request."
- REST create/update: "`reviewer_ids` | integer array | The ID of the users added as a reviewer to the merge request." GraphQL `mergeRequestSetReviewers`: "`reviewerUsernames` | `[String!]!` | Usernames of reviewers to assign."
- Groups appear only as approvers in approval rules (Premium, Ultimate): "You can add a group of users as approvers. All direct members of this group can approve the rule. Inherited members cannot approve the rule." (https://docs.gitlab.com/user/project/merge_requests/approvals/rules/#group-approvers). Code Owners can be auto-assigned as individual reviewers (Premium, Ultimate; automatic reviewer assignment).
- The REST filter `approver_ids[]` ("eligible approvers according to the approval rules. ... Premium and Ultimate only") and GraphQL `approver` ("Usernames of possible approvers") are the closest to "a review I could give because of a group rule".

**Can a bot request a review?** Docs confirm non-human requesters exist:
> "If a flow or external agent assigns you or requests your review, you still get a to-do item, even if you triggered it." (https://docs.gitlab.com/user/todos/#actions-that-create-to-do-items)
> "To-do items no longer created when you assign yourself or request your own review in GitLab 19.6."
The REST author object exposes "`author.bot` | boolean | If `true`, the author is a bot" (introduced 19.5); GraphQL `MergeRequestReviewer.bot`. Who requested a given review is not an attribute of the reviewers endpoint (B.6).

#### B.3 Can the account merge now under the project's rules

**`detailed_merge_status`** (REST, list and single responses) and `detailedMergeStatus` (GraphQL). All tiers, all offerings. Introduced in 15.6 (archived 16.0 page: "The `detailed_merge_status` field was introduced in GitLab 15.6."). https://docs.gitlab.com/api/merge_requests/#merge-status
> "Use `detailed_merge_status` instead of `merge_status` to account for all potential statuses."

Every value in the current REST docs, with the doc's meaning verbatim:

| REST value | Meaning (verbatim) | REST first documented | GraphQL `DetailedMergeStatus` (first sampled) |
|---|---|---|---|
| `approvals_syncing` | "The merge request's approvals are syncing." | 17.0 | `APPROVALS_SYNCING` (17.0) |
| `checking` | "Git is testing if a valid merge is possible." | ≤16.0 | `CHECKING` (≤16.0) |
| `ci_must_pass` | "A CI/CD pipeline must succeed before merge." | ≤16.0 | `CI_MUST_PASS` (≤16.0) |
| `ci_still_running` | "A CI/CD pipeline is still running." | ≤16.0 | `CI_STILL_RUNNING` (≤16.0) |
| `commits_status` | "Source branch should exist, and contain commits." | 17.4 | `COMMITS_STATUS` (16.9) |
| `conflict` | "Conflicts exist between the source and target branches." | 16.11 | `CONFLICT` (16.10) |
| `discussions_not_resolved` | "All discussions must be resolved before merge." | ≤16.0 | `DISCUSSIONS_NOT_RESOLVED` (≤16.0) |
| `draft_status` | "Can't merge because the merge request is a draft." | ≤16.0 | `DRAFT_STATUS` (≤16.0) |
| `jira_association_missing` | "The title or description must reference a Jira issue." | 16.7 | `JIRA_ASSOCIATION` (16.8) |
| `mergeable` | "The branch can merge cleanly into the target branch." | ≤16.0 | `MERGEABLE` (≤16.0) |
| `merge_request_blocked` | "Blocked by another merge request." | 17.4 (as `blocked_status` in 16.0 to 17.3) | `BLOCKED_STATUS` (≤16.0, still current) |
| `merge_time` | "May not be merged until after the specified time." | 17.5 | `MERGE_TIME` (17.6) |
| `need_rebase` | "The merge request must be rebased." | 16.11 | `NEED_REBASE` (16.10) |
| `not_approved` | "Approval is required before merge." | ≤16.0 | `NOT_APPROVED` (≤16.0) |
| `not_open` | "The merge request must be open before merge." | ≤16.0 | `NOT_OPEN` (≤16.0) |
| `preparing` | "Merge request diff is being created." | 17.4 | `PREPARING` (≤16.0) |
| `requested_changes` | "The merge request has reviewers who have requested changes." | 16.11 | `REQUESTED_CHANGES` (16.11) |
| `security_policy_pipeline_check` | "All pipelines for the latest commit must succeed before the merge request is merged when security policies are enforced." | 18.11 | `SECURITY_POLICY_PIPELINE_CHECK` (18.11) |
| `security_policy_violations` | "All security policies must be satisfied." | 17.5 behind flag `policy_mergability_check`; "generally available in GitLab 18.4" | `SECURITY_POLICIES_VIOLATIONS` (17.6) |
| `status_checks_must_pass` | "All status checks must pass before merge." | 17.4 (as `external_status_checks` in 16.0 to 17.3) | `EXTERNAL_STATUS_CHECKS` (≤16.0, still current) |
| `unchecked` | "Git has not yet tested if a valid merge is possible." | ≤16.0 | `UNCHECKED` (≤16.0) |
| `locked_paths` | "Paths locked by other users must be unlocked before merging to default branch." | 17.3 | `LOCKED_PATHS` (17.4) |
| `locked_lfs_files` | "LFS files locked by other users must be unlocked before merge." | 17.3 | `LOCKED_LFS_FILES` (17.4) |
| `title_regex` | "Checks whether the title matches the expected regex, if configured in project settings." | 18.0 | `TITLE_NOT_MATCHING` (18.0) |

Values that were documented and later disappeared or were renamed (so an old instance can return them): `blocked_status` (16.0 to 17.3), `external_status_checks` (16.0 to 17.3), `broken_status` "Can't merge into the target branch due to a potential conflict." (16.0 to 16.10; GraphQL `BROKEN_STATUS` 16.0 to 16.10), `policies_denied` "The merge request contains denied policies." (16.0 to 16.9), `security_policy_evaluation` "All security policies must be evaluated. Requires the `policy_mergability_check` feature flag to be enabled." (17.4 to 17.5; GraphQL `SECURITY_POLICIES_EVALUATING` in 17.4 only). GraphQL has one value absent from the REST list: `MISSING_LINKED_WORK_ITEM` ("Introduced as an experiment in GitLab 19.8. Merge request must have a Closes or Related link to a work item.").
Sources: https://archives.docs.gitlab.com/16.0/ee/api/merge_requests.html#merge-status , https://archives.docs.gitlab.com/16.11/ee/api/merge_requests.html#merge-status , https://archives.docs.gitlab.com/17.5/ee/api/merge_requests.html#merge-status (or `/17.5/api/merge_requests/`), https://docs.gitlab.com/api/graphql/reference/enums/#detailedmergestatus

**REST vs GraphQL naming differs** for five values (`merge_request_blocked`/`BLOCKED_STATUS`, `status_checks_must_pass`/`EXTERNAL_STATUS_CHECKS`, `jira_association_missing`/`JIRA_ASSOCIATION`, `security_policy_violations`/`SECURITY_POLICIES_VIOLATIONS`, `title_regex`/`TITLE_NOT_MATCHING`). GraphQL also exposes every check separately: `mergeabilityChecks` ("Introduced as an experiment in GitLab 16.5. Status of all mergeability checks of the merge request."), each with `identifier` (`CI_MUST_PASS`, `COMMITS_STATUS`, `CONFLICT`, `DISCUSSIONS_NOT_RESOLVED`, `DRAFT_STATUS`, `JIRA_ASSOCIATION_MISSING`, `LOCKED_LFS_FILES`, `LOCKED_PATHS`, `MERGE_REQUEST_BLOCKED`, `MERGE_TIME`, `MISSING_LINKED_WORK_ITEM`, `NEED_REBASE`, `NOT_APPROVED`, `NOT_OPEN`, `REQUESTED_CHANGES`, `SECURITY_POLICY_PIPELINE_CHECK`, `SECURITY_POLICY_VIOLATIONS`, `STATUS_CHECKS_MUST_PASS`, `TITLE_REGEX`) and `status` (`CHECKING`, `FAILED`, `INACTIVE` "disabled via settings", `SUCCESS`, `WARNING` "passed with a warning"). REST has no equivalent list: it returns one status only.

**`merge_status` is deprecated.**
> "`merge_status` deprecated in favor of `detailed_merge_status` in GitLab 15.6."
GraphQL: `mergeStatus` "Deprecated in GitLab 14.0. Renamed. Use `MergeRequest.mergeStatusEnum`"; `MergeStatus` values `CANNOT_BE_MERGED`, `CANNOT_BE_MERGED_RECHECK`, `CAN_BE_MERGED`, `CHECKING`, `UNCHECKED`.

**Asynchronous computation.**
- Single MR: "The mergeability (`merge_status`) of each merge request is checked asynchronously when a request is made to this endpoint. Poll this API endpoint to get the updated status." (https://docs.gitlab.com/api/merge_requests/#single-merge-request-response-notes; archived 16.0 adds "Introduced in GitLab 12.8")
- Lists: "Listing merge requests might not proactively update `merge_status` (which also affects the `has_conflicts`), as this can be an expensive operation. If you need the value of these fields from this endpoint, set the `with_merge_status_recheck` parameter to `true` in the query." (`#merge-requests-list-response-notes`)
- "`with_merge_status_recheck` | If `true`, this projection requests (but does not guarantee) an asynchronous recalculation of the `merge_status` field. GitLab ignores this attribute when it is requested by users without the Developer, Maintainer, or Owner role."
  Archived history (18.3 page): "`with_merge_status_recheck` changed in GitLab 15.11 with a flag named `restrict_merge_status_recheck` to be ignored for requests from users insufficient permissions. Disabled by default."
- New merge requests: "The `prepared_at` field might populate before these steps complete in the background: Create the pipelines. Check mergeability. Send notifications." and "To check the status of pipeline creation and the mergeability check: In the response for a single merge request, use the `head_pipeline` and `detailed_merge_status` attributes."
- Automation guidance treats two values as transient: "The `detailed_merge_status` attribute is not in either the `checking` or `approvals_syncing` states." (https://docs.gitlab.com/api/merge_request_approvals/#prevent-approval-resets-in-automated-merge-requests)

**Can the current user merge.**
- REST, single MR only: "`user.can_merge` | boolean | If `true`, the current authenticated user can merge this merge request." (in the "Retrieve a merge request" response table; not in the list tables; present in the 16.0 example).
- GraphQL, any MR node: `userPermissions { canMerge canApprove pushToSourceBranch removeSourceBranch updateMergeRequest }` — "`canMerge` | If `true`, the user can perform `can_merge` on this resource." Also `mergeable` ("Indicates if the merge request is mergeable."), `mergeOngoing`, `conflicts`, `shouldBeRebased`, `divergedFromTargetBranch`, `rebaseInProgress`, `sourceBranchExists`, `targetBranchExists`. Those checked in the 16.0 reference (`canMerge`, `canApprove`, `pushToSourceBranch`, `mergeable`, `mergeOngoing`, `conflicts`, `shouldBeRebased`, `divergedFromTargetBranch`, `rebaseInProgress`, `sourceBranchExists`) are all present (≤16.0).
- `can_merge` is about permission, `detailed_merge_status` about the checks; the docs give no single "this user can merge now" attribute.

**Protected branch "Allowed to merge".**
- Rule: "Only Maintainers and higher roles can merge into the default branch. Developers can merge any merge request that targets a non-protected branch." / "To determine if you have permission to merge a specific merge request, GitLab checks: Your role in the project. ... The branch protections of the target branch." (https://docs.gitlab.com/user/project/merge_requests/#merge-a-merge-request)
- `GET /projects/:id/protected_branches` returns `merge_access_levels[].access_level` (0, 30, 40, 60), `user_id`, `group_id` (Premium, Ultimate), `member_role_id` (Ultimate). All tiers. The doc page states no role for reading. The `master` source uses the read-code check: `get ':id/protected_branches' do authorize_read_code!` (https://gitlab.com/gitlab-org/gitlab/-/blob/master/lib/api/protected_branches.rb). Older versions were not checked (Unverified).
- Lighter alternative: `GET /projects/:id/repository/branches/:branch` returns "`developers_can_merge` | Whether users with the Developer role can merge to this branch." and "`can_push` | Whether the authenticated user can push to this branch." (https://docs.gitlab.com/api/branches/)
- "In push, merge, and unprotect access levels, `group_id` and `deploy_key_id` are `null` if you cannot view the group or deploy key."

**Individual blockers.**
- "`has_conflicts` | If `true`, the merge request has conflicts and cannot merge. Dependent on the `merge_status` property. Returns `false` unless `merge_status` is `cannot_be_merged`."
- "`blocking_discussions_resolved` | If `true`, all discussion threads in the merge request must be resolved before merging." (the wording describes the rule; the attribute name describes the state; see Unverified.)
- Rebase: status `need_rebase`; "`diverged_commits_count` | If set, contains the number of commits the source branch is behind the target branch." only with `include_diverged_commits_count=true` on the single-MR endpoint; `rebase_in_progress` with `include_rebase_in_progress=true`.
- `merge_after` ("If set, timestamp after which the merge request can be merged."): the page says both "introduced in GitLab 17.5" (history) and "Introduced in GitLab 17.8" (attribute row). GraphQL `mergeBefore` is an experiment from 19.6.
- `merge_error`: "If set, the error message shown when a merge fails. To check mergeability, use `detailed_merge_status` instead."

**Project settings that define the rules.** `GET /projects/:id` returns `only_allow_merge_if_pipeline_succeeds`, `allow_merge_on_skipped_pipeline`, `only_allow_merge_if_all_discussions_are_resolved`, `only_allow_merge_if_all_status_checks_passed` ("Ultimate only"), `merge_method` ("Possible values: `merge`, `rebase_merge`, or `ff`"), `squash_option`, `merge_pipelines_enabled`, `merge_trains_enabled`, `merge_trains_skip_train_allowed`, `merge_train_enforcement` (19.2 flag, GA 19.3), `automatic_rebase_enabled` (19.4), `remove_source_branch_after_merge`, `permissions.project_access.access_level`. https://docs.gitlab.com/api/projects/
> "Any default role on a project to read the project's properties." / "The fields returned in responses vary based on the permissions of the authenticated user."
The docs do not say which role each field needs. GraphQL `Project` has `onlyAllowMergeIfPipelineSucceeds`, `allowMergeOnSkippedPipeline`, `onlyAllowMergeIfAllDiscussionsAreResolved`, `onlyAllowMergeIfAllStatusChecksPassed`, `mergeRequestsFfOnlyEnabled`, `squashReadOnly`, `maxAccessLevel`, `branchRules { branchProtection squashOption }`.

#### B.4 Checks

**Head pipeline.** REST single MR: "`head_pipeline[]` | Pipeline that runs on the HEAD commit of the merge request's source branch. Use instead of `pipeline`, because it contains more complete information. Exposed only if the current user can view pipelines for this project." with `status`, `sha`, `source`, `created_at`, `started_at`, `finished_at`, `updated_at`, `detailed_status.{text,label,group}`, `yaml_errors`, `web_url`. Not in list responses. `GET /projects/:id/merge_requests/:merge_request_iid/pipelines` lists all pipelines of the MR. GraphQL `headPipeline { status detailedStatus finishedAt warnings jobs }`, `pipelines` ("no more than the most recent 500 pipelines will be returned"), `hasCi`. All tiers; ≤16.0.

Pipeline status values (REST filter and GraphQL `PipelineStatusEnum`): `created`, `waiting_for_resource`, `preparing`, `waiting_for_callback`, `pending`, `running`, `success`, `failed`, `canceling`, `canceled`, `skipped`, `manual`, `scheduled`. https://docs.gitlab.com/api/pipelines/

Who can see pipelines: https://docs.gitlab.com/user/permissions/ — "View pipelines tab in MR" footnote: "Non-members and Guests: Only if the project is public. Planners: Only if the project is public or **Project-based pipeline visibility** is enabled."

**Jobs.** `GET /projects/:id/pipelines/:pipeline_id/jobs` returns `status`, `allow_failure`, `name`, `stage`. Job status values: `canceled`, `canceling`, `created`, `failed`, `manual`, `pending`, `preparing`, `running`, `scheduled`, `skipped`, `success`, `waiting_for_callback`, `waiting_for_resource`. https://docs.gitlab.com/api/jobs/#job-status-values. GraphQL `CiJob { name status allowFailure manualJob retried finishedAt }`.

**External commit statuses.** `GET /projects/:id/repository/commits/:sha/statuses` returns `name`, `status`, `allow_failure`, `pipeline_id` filter (17.9). They are jobs in an `external` stage of a pipeline:
> "Add or update the status of a commit represented by a job in an `external` stage." / "If no suitable pipeline exists, a new pipeline is created with `CI_PIPELINE_SOURCE: external`." (https://docs.gitlab.com/api/commits/#set-commit-pipeline-status)

**What "required" means.** GitLab has no per-job "required check" list in these docs. The rule is on the pipeline as a whole, and it is a project setting:
> "You can configure your project to require a complete and successful pipeline before merge. This configuration works for both: GitLab CI/CD pipelines. Pipelines run from an external CI integration." (https://docs.gitlab.com/user/project/merge_requests/auto_merge/#require-a-successful-pipeline-for-merge)
> "When jobs are allowed to fail (`allow_failure: true`) an orange warning indicates that a job failed. However, the pipeline is successful and the associated commit is marked as passed with no warnings." (https://docs.gitlab.com/ci/yaml/#allow_failure)
> "Merge request pipelines have the highest priority for the **Pipelines must succeed** setting. If multiple pipeline types run for the same merge request, GitLab checks only the merge request pipelines for success."
> "When you set **Pipelines must succeed** for a project, skipped pipelines prevent merge requests from merging." unless "Skipped pipelines are considered successful" (`allow_merge_on_skipped_pipeline`).

**Pipeline required but none created.**
> "This setting also prevents merge requests from merging if there is no pipeline"
> "The setting requires the existence of a successful pipeline, not the absence of failed pipelines. A merge request with no pipelines at all is not considered to have a successful pipeline, and cannot merge."
The docs do not name the `detailed_merge_status` returned in that case; `ci_must_pass` ("A CI/CD pipeline must succeed before merge.") is the only matching value (Unverified).

**External status checks.** **Ultimate**; all offerings. `GET /projects/:id/merge_requests/:merge_request_iid/status_checks` returns `id`, `name`, `external_url`, `status`. https://docs.gitlab.com/api/status_checks/ and https://docs.gitlab.com/user/project/merge_requests/status_checks/
> "External status checks have the following states: `pending` - The default state. No response has been received by the merge request from the external service. `passed` - A response from the external service has been received and approved by it. `failed` - A response from the external service has been received and denied by it."
> "Status checks fail if they stay in the pending state for more than two minutes."
> "By default, merge requests in projects can be merged even if external status checks fail." Blocking needs the project setting "Status checks must succeed".
> "External status check responses can be viewed by: Users with the Reporter, Developer, Maintainer, or Owner role in the project. Any authenticated user who can view the merge request when the project has internal visibility"
The archived 16.0 page shows the `status` field as "Introduced with a flag named `status_checks_add_status_field`". The response has no timestamp. No GraphQL field on `MergeRequest` lists status check results; only the aggregate check `STATUS_CHECKS_MUST_PASS` and `BranchRule.externalStatusChecks` (the configured services).

**Read-only token.** All of the above are `GET` endpoints, so `read_api` suffices on the scope side; the limits are role-based (pipeline visibility, Reporter for status checks, Ultimate for status checks).

#### B.5 Review threads and their resolution

**REST.** `GET /projects/:id/merge_requests/:merge_request_iid/discussions`. All tiers; ≤16.0. https://docs.gitlab.com/api/discussions/#list-all-merge-request-discussion-items
> "`notes[].resolved` | If `true`, the note is resolved (merge requests only)." / "`notes[].resolvable` | If `true`, the note can be resolved." / "`notes[].resolved_by` | The user who resolved the note." / "`notes[].resolved_at` | When the note was resolved (ISO 8601 format)."
> "By default, `GET` requests return 20 results at a time because the API results are paginated."
Resolution is carried by notes inside each discussion; `individual_note` distinguishes plain comments. The Discussions API cannot filter system notes ("The Discussions API does not support this filter.").

**GraphQL.** `discussions { nodes { resolvable resolved resolvedAt resolvedBy } }` plus counters on the MR: "`resolvableDiscussionsCount` | Number of user discussions that are resolvable", "`resolvedDiscussionsCount`", "`mergeableDiscussionsState` | Indicates if all discussions in the merge request have been resolved, allowing the merge request to be merged.", `userDiscussionsCount`. `mergeableDiscussionsState` ≤16.0; `resolvableDiscussionsCount` first sampled at 17.9. REST has no counters: the client must page through discussions, or read `blocking_discussions_resolved` / `detailed_merge_status: discussions_not_resolved`.

**Who can resolve.**
> "You must have the Developer, Maintainer, or Owner role, or be the author of the change being reviewed." (`PUT /projects/:id/merge_requests/:merge_request_iid/discussions/:discussion_id?resolved=true`)
> "You can't resolve a standard comment until someone replies to it and it becomes a thread." (https://docs.gitlab.com/user/discussions/)
The rule that blocks merging is the project setting "All threads must be resolved" (`only_allow_merge_if_all_discussions_are_resolved`). Outdated threads can auto-resolve: "Threads are now resolved if a push makes a diff section outdated."

#### B.6 Change requests, re-requested reviews, approvals

**"Request changes" review outcome.** All tiers for the outcome itself. First documented in the 16.9 docs (absent in 16.8). Release post: https://docs.gitlab.com/releases/16/gitlab-16-9-released/
> "Request changes on merge requests — Tier: Free, Premium, Ultimate ... Now, when you complete your review, you can select from three options: Comment ... Approve ... Request changes: Submit feedback that should be addressed before merging. ... Currently, ending your review with Request changes doesn't block the merge request from being merged"
Role: "Submit a review with **Request changes**" is ticked for Planner and above with the approval footnote, and since 19.6: "To request changes, you must have permission to approve the merge request. Otherwise, your review is submitted as a comment." ("Changed in GitLab 19.6 to require permission to approve the merge request.")

**The merge block is tier-limited.** https://docs.gitlab.com/user/project/merge_requests/reviews/#prevent-merge-when-you-request-changes — **Premium, Ultimate**; all offerings.
> "Introduced in GitLab 16.11 with a feature flag named `mr_reviewer_requests_changes`. Disabled by default." / "Enabled by default on GitLab.com and GitLab Self-Managed in GitLab 17.2." / "Feature flag removed in GitLab 17.3."
> "A reviewer requesting changes blocks a merge request from merging. ... To unblock the merge request, the reviewer who requested changes should re-review and approve the merge request."
Removal (17.8): "If you previously requested changes, you can remove your change request." Bypass: "another user with permission to merge the merge request can override this check"; "Changed in GitLab 19.8 so that a later request for changes removes the bypass."
The matching status `requested_changes` is first documented in REST 16.11.

**Reviewer states.** REST `GET /projects/:id/merge_requests/:merge_request_iid/reviewers` returns `user`, `state`, `created_at`. All tiers.
> "`created_at` | When the user became a reviewer of the merge request."
> "`state` | Review state of the reviewer. Possible values: `unreviewed`, `review_started`, `reviewed`, `requested_changes`, `approved`, `unapproved`, or `review_failed`. Only the GitLab Duo Code Review bot can have the `review_failed` state."
The value list appears only in the current (`master`) page; archived pages up to 19.5 show only the example (`unreviewed`, `reviewed`). The reviewers array inside the MR object carries no state.

GraphQL `MergeRequestReviewState`, every value (https://docs.gitlab.com/api/graphql/reference/enums/#mergerequestreviewstate):

| Value | Description (verbatim) | First sampled |
|---|---|---|
| `UNREVIEWED` | "Awaiting review from merge request reviewer." | ≤16.0 |
| `REVIEWED` | "Merge request reviewer has reviewed." | ≤16.0 |
| `REQUESTED_CHANGES` | "Merge request reviewer has requested changes." | 16.6 (absent in 16.3) |
| `APPROVED` | "Merge request reviewer has approved the changes." | 16.11 (absent in 16.10) |
| `UNAPPROVED` | "Merge request reviewer removed their approval of the changes." | 16.11 |
| `REVIEW_STARTED` | "Merge request reviewer has started a review." | 17.4 (absent in 17.2) |
| `REVIEW_FAILED` | "GitLab Duo Code Review failed to complete its review. Only the GitLab Duo Code Review bot can have this state." | only in `master` (absent in 19.5) |

Read per reviewer with `reviewers { nodes { username mergeRequestInteraction { reviewState approved approvedAt canMerge } } }`. `approvedAt` first sampled at 19.5. `changeRequesters` ("Users that have requested changes to the merge request.") first sampled at 17.9. Mutations: `mergeRequestRequestChanges` (first sampled 18.9), `mergeRequestDestroyRequestedChanges` (17.9), `mergeRequestReviewerRereview` (≤16.0).

**When the author re-requests review.** User docs: "the author of the merge request can request a new review from the reviewer ... GitLab creates a new to-do item for the reviewer, and sends them a notification email." (quick action `/request_review @user`). The docs do not state the resulting state. The `master` source resets it to unreviewed and removes that reviewer's approval:
> `has_unapproved = remove_approval(merge_request, user).present?` / `break error("Failed to update reviewer") unless reviewer.update(state: :unreviewed)` / `todo_service.create_request_review_todo(merge_request, current_user, reviewer)`
(https://gitlab.com/gitlab-org/gitlab/-/blob/master/app/services/merge_requests/request_review_service.rb). So after a re-request the reviewer no longer shows `requested_changes`; nothing in the reviewers endpoint records that a change request existed before. No timestamp of the re-request is exposed there (see B.11).

**Approvals.** https://docs.gitlab.com/api/merge_request_approvals/
> "The following endpoints are available on all tiers, including Free: Approve merge request. Unapprove a merge request. Reset approvals for a merge request. Retrieve approval state for a merge request. All other endpoints require Premium or Ultimate"

**The tier statement of this page changed.** Every minor from 16.0 to 19.5 was checked (`https://archives.docs.gitlab.com/<v>/ee/api/merge_request_approvals.html` or `/<v>/api/merge_request_approvals/`):
- 16.0 to 16.10: each endpoint, including "Approve merge request" and "Get Configuration" (`GET .../approvals`), is marked "Moved to GitLab Premium in 13.9."
- 16.9 to 19.1: the page header reads "Tier: Premium, Ultimate".
- 19.2 onwards: "Tier: Free, Premium, Ultimate" and the "available on all tiers, including Free" sentence. No history note says whether the product or only the documentation changed.
- Source check: `lib/api/merge_request_approvals.rb`, which sits outside the `ee/` directory, already defines `get 'approvals'`, `post 'approve'` (with `optional :sha ... 'When present, must have the HEAD SHA of the source branch'`) and `post 'unapprove'` at tags `v13.9.0-ee` and `v16.0.0-ee` (https://gitlab.com/gitlab-org/gitlab/-/blob/v16.0.0-ee/lib/api/merge_request_approvals.rb, https://gitlab.com/gitlab-org/gitlab/-/blob/v13.9.0-ee/lib/api/merge_request_approvals.rb). The EE-only additions (`approval_state`, rules) live in `ee/lib/ee/api/merge_request_approvals.rb`. This points to a documentation correction, but behaviour on a Free instance was not tested (Unverified).

- `GET /projects/:id/merge_requests/:merge_request_iid/approvals` (all tiers per the 19.2+ docs): `approved`, `approved_by[].user`, `approved_by[].approved_at` (first documented 18.4), `user_can_approve` and `user_has_approved` (first documented 19.5), and on Enterprise Edition `approvals_required`, `approvals_left`, `approval_rules_left[]` (first documented 19.5), `suggested_approvers`, `has_approval_rules`. The 16.0 example shows only `approvals_required`, `approvals_left`, `approved_by[].user` and merge request fields.
  > "GitLab Enterprise Edition returns every attribute in the following table, with or without a license. ... GitLab Community Edition returns only `approved`, `approved_by`, `user_can_approve`, and `user_has_approved`."
  > "On GitLab Enterprise Edition, including without a license, `approved` is `true` when the configured approval rules are satisfied. When no approval rules apply, `approved` is `true` even when `approved_by` is empty. On GitLab Community Edition, `approved` is `true` only when at least one approval exists."
- `GET /projects/:id/merge_requests/:merge_request_iid/approval_state` (**Premium, Ultimate**): per-rule `approved`, `approved_by`, `approval_rules_overwritten`. "Users not matching an approval rule are not returned."
- `GET /projects/:id/approvals` (**Premium, Ultimate**): `reset_approvals_on_push`, `selective_code_owner_removals`, `merge_requests_author_approval`, `merge_requests_disable_committers_approval`, `require_reauthentication_to_approve` (introduced 17.1; `require_password_to_approve` deprecated 16.9).
- GraphQL: `approved`, `approvalsRequired`, `approvalsLeft`, `approvedBy`, `approvalState { rules }`, `userPermissions.canApprove` (all ≤16.0).
- List filters: `approved_by_ids[]`, `approved_by_usernames[]`, `approver_ids[]` ("Premium and Ultimate only").

**Tier difference.** https://docs.gitlab.com/user/project/merge_requests/approvals/
> "GitLab Free allows all users with at least the Developer role to approve merge requests. These approvals are optional and don't prevent merging without approval."
> "Required approvals — Tier: Premium, Ultimate ... Without these approvals, merging is not possible."
So `detailed_merge_status: not_approved` depends on Premium/Ultimate approval rules.

#### B.7 Draft

REST: "`draft` | boolean | If `true`, the merge request is marked in a `draft` state." and "`work_in_progress` | boolean | Deprecated. Use `draft` instead." Both in list and single responses; ≤16.0. Filter `draft` introduced 19.0, `wip` deprecated 19.0. GraphQL `draft: Boolean!`. Status `draft_status`. All tiers. https://docs.gitlab.com/user/project/merge_requests/drafts/
> "Merge requests marked as **Draft** cannot merge until you remove the **Draft** flag, even if they meet all other merge criteria"
Draft is title-driven ("Add `[Draft]`, `Draft:` or `(Draft)` to the beginning of the merge request's title") and can be set by a commit message ("`draft:`, `Draft:`, `fixup!`, or `Fixup!`").

#### B.8 Stacked merge requests

**Stacked merge requests (detected by GitLab).** All tiers, all offerings. https://docs.gitlab.com/user/project/merge_requests/reviews/stacked_merge_requests/
> "Introduced in GitLab 19.1." / "Same-author requirement introduced in GitLab 19.2."
> "GitLab detects a stack automatically. A merge request joins a stack when it targets another open merge request's source branch, or when another open merge request targets its source branch. Both merge requests must have the same author. If a merge request in the chain has a different author, the stack stops before that merge request. A stack can contain up to 20 merge requests."
GraphQL only: "`stack` | `[MergeRequest!]` | Other open merge requests in the same stack as this merge request, ordered from the top of the stack to the bottom. Returns null if this merge request is not part of a stack, or if the stack contains more than 20 merge requests. Returns an error when all `stack` fields in one request return more than 420 merge requests in total". First sampled at 19.1. No REST attribute for stacks is documented.

**Inference on older versions.** The same rule can be computed from `source_branch`, `target_branch`, `source_project_id`, `target_project_id`, `author.id` (REST list attributes, ≤16.0).

**Stacked diffs (`glab stack`).** All tiers; "Status: Experiment"; "Released in v1.42.0 of the GitLab CLI as an experiment." https://docs.gitlab.com/user/project/merge_requests/stacked_diffs/
> "When you sync the stack, each diff becomes a merge request, and GitLab shows them as stacked merge requests."

**Automatic retargeting when the lower MR merges.** All tiers, all offerings. https://docs.gitlab.com/user/project/merge_requests/#update-merge-requests-when-target-branch-merges
> "GitLab can update up to four open merge requests that target the same branch. When you merge that branch and delete it, GitLab retargets them to the branch you merged into."
> "GitLab retargets open merge requests only if you delete the source branch as part of the merge. If you delete the source branch after the merge, GitLab does not retarget open merge requests."
The section has no history note (version not stated). GraphQL `retargeted` ("Indicates if merge request was retargeted.") first sampled at 16.11. If auto-merge was set on the upper MR, a to-do is created: "GitLab cancels auto-merge on your merge request for one of these reasons: Its target branch was merged and deleted."

**Merge request dependencies (explicit blocks).** **Premium, Ultimate**; all offerings. https://docs.gitlab.com/user/project/merge_requests/dependencies/
> "the dependent merge requests cannot merge until the **Merge request dependencies must be merged** merge check is satisfied."
> "A GitLab Premium project's merge request can depend on any other merge request, even in a GitLab Free project. A GitLab Free project's merge request cannot depend on other merge requests."
> "GitLab versions 16.7 and later support indirect, nested dependencies. A merge request can have up to 10 blockers, and in turn it can block up to 10 other merge requests."
REST (no history notes; first documented by the archive): `GET /projects/:id/merge_requests/:merge_request_iid/blocks` (17.4), `POST .../blocks` and `DELETE .../blocks/:block_id` (17.5), `GET .../blockees` (17.7). "If the user does not have access to the blocking merge request, no `blocking_merge_request` attribute is returned." GraphQL `blockingMergeRequests { totalCount hiddenCount visibleMergeRequests }` ("Introduced as an experiment in GitLab 16.5"). Status: REST `merge_request_blocked` (17.4+, `blocked_status` before), GraphQL `BLOCKED_STATUS`.

#### B.9 Auto-merge and merge trains

**Auto-merge.** All tiers, all offerings. https://docs.gitlab.com/user/project/merge_requests/auto_merge/
> "Enhanced auto-merge: Introduced in GitLab 16.5 with two feature flags named `merge_when_checks_pass` and `additional_merge_when_checks_ready`. Disabled by default. ... Generally available in GitLab 17.7. Feature flag `merge_when_checks_pass` removed."
> "The merge request auto-merges when all required checks complete successfully"
> "A CI/CD pipeline must complete successfully, regardless of the project setting."
Cancellation rules: "If you add new commits to the merge request, GitLab cancels the request to ensure the new changes receive a review before merge." and, for semi-linear or fast-forward projects without automatic rebase, "If you add new commits to the target branch ... GitLab cancels the request".

Reading it:
- REST: "`merge_when_pipeline_succeeds` | boolean | If `true`, the merge request is set to auto-merge." and "`merge_user` | The user who merged this merge request, the user who set it to auto-merge, or `null`." No `auto_merge_enabled` or strategy attribute is documented in the REST response. The request parameter `merge_when_pipeline_succeeds` is "Deprecated in GitLab 17.11. Use `auto_merge` instead."
- GraphQL: "`autoMergeEnabled` | Indicates if auto merge is enabled for the merge request.", "`autoMergeStrategy` | Selected auto merge strategy.", `availableAutoMergeStrategies` (all ≤16.0); "`mergeWhenPipelineSucceeds` | Deprecated in GitLab 17.11. Renamed. Use `MergeRequest.autoMergeEnabled` instead." `MergeStrategyEnum` now: `ADD_TO_MERGE_TRAIN_WHEN_CHECKS_PASS` (first sampled 17.2), `MERGE_TRAIN`, `MERGE_WHEN_CHECKS_PASS` (16.3). `MERGE_WHEN_PIPELINE_SUCCEEDS` and `ADD_TO_MERGE_TRAIN_WHEN_PIPELINE_SUCCEEDS` are present in samples 16.0 to 17.9 and gone from 17.11.
- Cancel: `POST .../cancel_auto_merge` ("Introduced in GitLab 19.5", returns the MR; `403`, `409 Can't cancel the automatic merge`, `429`); `POST .../cancel_merge_when_pipeline_succeeds` deprecated in 19.5 (returns `201` with `status: success|error`).

**Merge trains.** **Premium, Ultimate**; all offerings. https://docs.gitlab.com/ci/pipelines/merge_trains/ and https://docs.gitlab.com/api/merge_trains/
> "You must have the Developer, Maintainer, or Owner role." (API prerequisite)
- `GET /projects/:id/merge_trains` (`scope=active|complete`, `sort`), `GET /projects/:id/merge_trains/:target_branch`, `GET /projects/:id/merge_trains/merge_requests/:merge_request_iid` (per-MR status), `POST /projects/:id/merge_trains/merge_requests/:merge_request_iid` (`auto_merge`, `sha`, `squash`; `201` added, `202` scheduled). Present in the 16.0 archive.
- "`status` | Status of the merge request on the merge train. Possible values for active merge trains: `idle`, `fresh`, or `stale`. Possible values for complete merge trains: `merging`, `merged`, or `skip_merged`." Also `created_at`, `updated_at`, `merged_at`, `duration`, `pipeline`, `target_branch`, `user`.
- Position: "The REST API response does not include an explicit queue position for each merge request ... For an exact queue position, sort by `id` in ascending order, or use the GraphQL API `MergeTrainCar.index` field."
- GraphQL: `mergeTrainCar` ("Introduced as an experiment in GitLab 17.2") with "`index` | Zero-based position of the car in the merge train. Returns `null` if the car is not active in a merge train.", `status` (`CarStatus`: `FRESH`, `IDLE`, `MERGED`, `MERGING`, `SKIP_MERGED`, `STALE`), `createdAt`, `mergedAt`, `pipeline`; `Project.mergeTrains` ("experiment in GitLab 17.1"). `mergeTrainIndex` and `mergeTrainsCount` are "Deprecated in GitLab 17.4".
- "After a merge request joins a merge train, new conversation threads do not remove it from the train or prevent the merge, even when all threads must be resolved is enabled."
- Parallel limit: "The default limit is 20."

#### B.10 Size of the change

- REST single MR: "`changes_count` | string | If set, the number of changes made on the merge request. Empty when the merge request is created. Populates asynchronously. A string, not an integer. When a merge request has too many changes to display and store, the value is capped at 1000 and returns the string `"1000+"`." Not in list responses. It counts changed files, not lines (the attribute text says "number of changes"; see Unverified for the unit).
- GraphQL: "`diffStatsSummary` | Summary of which files were changed in the merge request." with "`additions` | Number of lines added.", "`deletions` | Number of lines deleted.", "`changes` | Number of lines changed.", "`fileCount` | Number of files changed." Also `diffStats(path)` per file and `commitCount`. ≤16.0.
- **No REST equivalent for line counts** appears in the merge request response tables. The REST routes to the diff are `GET .../diffs`, `GET .../raw_diffs`, `GET .../changes` and `GET .../versions`, which return diff content.

#### B.11 Timestamps: which states carry one

| State | Timestamp | Where |
|---|---|---|
| Created, last updated | `created_at`, `updated_at` | REST list and single; GraphQL `createdAt`, `updatedAt` |
| Prepared (diff created) | `prepared_at`: "populates one time, after the preparation steps are complete or scheduled, and is not updated if more changes are added." Introduced 16.1 | REST; GraphQL `preparedAt` |
| Merged, closed | `merged_at`, `closed_at`; GraphQL `mergedAt`, `closedAt`, `timeToMerge` | REST list and single |
| Closed, reopened, merged events | `GET .../resource_state_events`: `state`, `created_at`, `user`. "This API does not track the initial state (`created` or `opened`) of resources." | REST, all tiers |
| Pipeline | `head_pipeline.created_at`, `started_at`, `finished_at`, `updated_at`; `latest_build_started_at`, `latest_build_finished_at` | REST single only; GraphQL `headPipeline.finishedAt` |
| Approval by a user | `approved_by[].approved_at` ("Timestamp of when the user approved the merge request."), first documented 18.4 | REST `/approvals`; GraphQL `UserMergeRequestInteraction.approvedAt` (first sampled 19.5) |
| Became a reviewer | reviewers `created_at`: "When the user became a reviewer of the merge request." | REST `/reviewers` |
| Thread resolved | `notes[].resolved_at`; GraphQL `Discussion.resolvedAt` | REST discussions |
| Merge train | `created_at`, `updated_at`, `merged_at`, `duration` | REST merge trains; GraphQL `MergeTrainCar` |
| Merge schedule | `merge_after` (a rule, not an event) | REST |
| First deployment | `first_deployed_to_production_at` | REST single |
| To-do created | to-do `created_at` with `action_name` | `GET /todos` |

**No timestamp is documented for:** a `detailed_merge_status` change or "became mergeable"; a reviewer's state change (the reviewers endpoint has only `created_at`, `state`, `user`); marking draft or ready; a review being requested again; changes being requested; an external status check result; auto-merge being set.

**Indirect sources for those events.** System notes carry `created_at` and are readable with `GET /projects/:id/merge_requests/:merge_request_iid/notes?activity_filter=only_activity` ("`only_activity`: Returns only system notes."), GraphQL `notes(filter: ONLY_ACTIVITY)`. The docs describe system notes as "`<Author> <action> <time ago>`" and list merge request filter categories "Approvals", "Assignees & Reviewers", "Comments", "Commits & branches", "Edits", "Labels". The docs do not specify the wording of individual system notes (draft, ready, review requested, changes requested), so parsing them relies on undocumented text (Unverified). The source shows a system note is created on re-request: `::SystemNoteService.request_review(merge_request, merge_request.project, current_user, user, has_unapproved)`. To-do items give dated signals for review requests and reviews (B.12).

#### B.12 Keeping state fresh without webhooks

**Webhooks need rights a member rarely has.** https://docs.gitlab.com/user/project/integrations/webhooks/
> "For project webhooks, you must have the Maintainer or Owner role for the project. For group webhooks, you must have the Owner role for the group." Group webhooks: "Tier: Premium, Ultimate".

**Polling.** The docs themselves prescribe polling for mergeability ("Poll this API endpoint to get the updated status.") and for rebase. List endpoints accept `updated_after` and `order_by=updated_at`.

**Rate limits on GitLab.com** (https://docs.gitlab.com/user/gitlab_com/rate_limits/):
> "The Free limits and the limits for unauthenticated traffic are in effect. ... The Premium and Ultimate limits and the limits for a top-level group are not in effect."
> "limits reflect your plan and apply for each user and for each top-level group."

| Limit | Free | Premium | Ultimate |
|---|---|---|---|
| Sustained, authenticated traffic for a user | 5,000 each hour | 15,000 each hour | 25,000 each hour |
| Burst, authenticated traffic for a user | 100 each minute for API traffic (300 for web traffic) | 1,250 each minute | 2,000 each minute |
| Traffic for a top-level group | 5,000 each hour; burst 400 each minute | burst 5,000 each minute | burst 10,000 each minute |
| Unauthenticated, per IP | 60 each hour (GraphQL 240 each hour) | same | same |

> "These limits apply to API requests, web requests, and authenticated Git over HTTPS requests."
> "The new Premium and Ultimate limits are planned to take effect in January 2027"
"Current rate limits" that also apply: "Authenticated API traffic for a user | 2,000 requests each minute", "Requests with an expired OAuth access token, for each token | 60 requests each hour", "Single project requests (`/api/v4/projects/:id`) | 400 requests each minute", "Projects list requests (`/api/v4/projects`) | 2,000 requests every 10 minutes", "Note creation on issues and merge requests | 60 requests each minute". Rebase API: "On GitLab.com, the limit is 30 requests every minute." To-do list: "The default is 300 requests every minute" (19.6, flag `todos_list_api_rate_limit`, disabled by default).

Handling: "GitLab responds with a `429 Too Many Requests` status code ... Responses to throttled requests include a `Retry-After` header ... All responses, throttled or not, include `RateLimit-Limit`, `RateLimit-Remaining`, and related headers". Caveat: "Rate limiting responses for the Projects, Groups, and Users APIs do not include informational headers."

**Self-Managed limits are admin-defined.** https://docs.gitlab.com/administration/settings/user_and_ip_rate_limits/ (all tiers; Self-Managed)
> "The following limits are disabled by default: Unauthenticated API requests (per IP). ... Authenticated API requests (per user)."
> "GitLab Self-Managed and GitLab Dedicated instances have their own limits, which the operator of the instance controls."

**ETag / conditional requests.** No `ETag`, `If-None-Match` or `304 Not Modified` support is documented for merge request, approvals, discussions, pipelines or to-do endpoints. In `doc/api`, conditional requests are documented only for Orbit and GLQL endpoints; the `304` mentions on the merge requests page concern subscribe/unsubscribe/to-do creation. No GraphQL subscription is documented in `doc/api/graphql`.

**To-Do List API as a signal.** `GET /todos` (all tiers, all offerings; filters `action`, `author_id`, `project_id`, `group_id`, `state=pending|done`, `type=MergeRequest`). https://docs.gitlab.com/api/todos/
> "Values can be one of `assigned`, `mentioned`, `build_failed`, `marked`, `approval_required`, `unmergeable`, `directly_addressed`, `merge_train_removed`, `review_requested`, `member_access_requested`, `review_submitted`, `review_approved`, `review_changes_requested`, `okr_checkin_requested`, `added_approver`, ..."
- There is **no `mergeable` action**. `unmergeable` exists: "An open merge request cannot be merged due to conflict, and one of the following is true: You're the author. You're the user that set the merge request to automatically merge after a pipeline succeeds."
- `build_failed`: "The CI/CD pipeline for your merge request fails."
- `review_requested`: "Someone else requests your review on a merge request." Re-request: "GitLab creates a new to-do item for the reviewer".
- `review_submitted`: "When someone reviews your merge request, you receive one to-do item per reviewer. When the same reviewer reviews it again, their earlier to-do item is marked as done and a new one is created." ("Review to-do items changed to one per reviewer in GitLab 19.5.")
- `review_approved`, `review_changes_requested`: "introduced in GitLab 19.6 with a flag named `review_decision_todo_actions`. Disabled by default." Then: "now depend on the feature flag named `ordered_review_decisions`, which is enabled on GitLab.com and disabled by default on GitLab Self-Managed and GitLab Dedicated."
- Auto-merge cancelled: "Its target branch was merged and deleted." / "Its target branch has new commits, and you must rebase your merge request."
- `approval_required` only if the user opted in: "If your notification setting is set to **Custom** and **Merge request you're eligible to approve is created** is selected, you get a to-do item when you are eligible to approve a merge request."
- "For other actions that create to-do items like assignments or review requests, you receive only one notification per action type, even if that action occurs multiple times in the same issue or merge request."
- Versions: the REST page lists `review_requested`, `review_submitted`, `added_approver` as filter values only from the 19.5 docs; the 16.0 page lists "`assigned`, `mentioned`, `build_failed`, `marked`, `approval_required`, `unmergeable`, `directly_addressed`, `merge_train_removed` or `member_access_requested`". GraphQL `TodoActionEnum` has `review_requested` ≤16.0, `review_submitted` from the 16.3 sample, `added_approver` from 16.11.
- Scope: `GET`, so `read_api`; fine-grained "Read | User | `GET` | `/todos`". Marking done is `POST /todos/:id/mark_as_done` (write).
- GitLab.com SSO caveat for the UI: "SSO is enforced when viewing your To-Do List. Your to-do items are masked if your SSO session has expired" while "SSO enforcement does not apply to API requests."

---

### C. What can be done

#### C.1 Merge with the project's default method

`PUT /projects/:id/merge_requests/:merge_request_iid/merge`. All tiers, all offerings. https://docs.gitlab.com/api/merge_requests/#merge-a-merge-request

**All documented parameters.**

| Attribute | Type | Required | Description (verbatim) |
|---|---|---|---|
| `id` | integer or string | Yes | "The ID or URL-encoded path of the project." |
| `merge_request_iid` | integer | Yes | "The internal ID of the merge request." |
| `auto_merge` | boolean | No | "If `true`, the merge request merges when checks pass." |
| `merge_commit_message` | string | No | "Custom merge commit message." |
| `merge_when_pipeline_succeeds` | boolean | No | "Deprecated in GitLab 17.11. Use `auto_merge` instead." |
| `sha` | string | Conditional | "If present, this SHA must match the HEAD of the source branch. Use to ensure that only reviewed commits are merged. Required if the require a commit SHA on the merge requests API setting is enabled for the group or instance." |
| `should_remove_source_branch` | boolean | No | "If `true`, removes the source branch." |
| `squash_commit_message` | string | No | "Custom squash commit message." |
| `squash` | boolean | No | "If `true`, squash all commits into a single commit on merge." |

**Documented errors.**

| Status | Message | Reason (verbatim) |
|---|---|---|
| `400` | `SHA must be provided when merging` | "Require a commit SHA on the merge requests API is enabled, but no `sha` parameter was provided." |
| `401` | `401 Unauthorized` | "This user does not have permission to accept this merge request." |
| `405` | `405 Method Not Allowed` | "The merge request cannot merge." |
| `409` | `SHA does not match HEAD of source branch` | "The provided `sha` parameter does not match the HEAD of the source." |
| `422` | `Branch cannot be merged` | "The merge request failed to merge." |

Note that a permission failure is `401`, not `403`. Versions: `merge_commit_message`, `merge_when_pipeline_succeeds`, `sha`, `should_remove_source_branch`, `squash_commit_message`, `squash` and the `401`/`405`/`409`/`422` rows are all in the 16.0 archive (≤16.0). `auto_merge` is first documented in 17.11. The `400` row is first documented in 19.3 (setting introduced in 19.2).

**`sha` requirement setting.** All tiers, all offerings; Owner of the group or administrator. https://docs.gitlab.com/user/group/manage/#require-a-commit-sha-on-the-merge-requests-api
> "Introduced in GitLab 19.2. Enabled by default for new groups." / "Changed to disabled by default for new groups in GitLab 19.2.6, 19.3.2, and 19.4."
> "GitLab rejects calls to the merge a merge request endpoint that omit the `sha` parameter, and returns a `400` error."
> "For GitLab Self-Managed and GitLab Dedicated, this setting is enabled by default for new groups created in: GitLab 19.2.0 to GitLab 19.2.5. GitLab 19.3.0 to GitLab 19.3.1"
GraphQL `mergeRequestAccept` always requires it: "`sha` | `String!` | HEAD SHA at the time when the merge was requested."

**Can the caller choose the merge method? No.** The parameter list has none, and the method is a project setting.
> "The merge method you select for your project determines how the changes in your merge requests are merged into an existing branch." (https://docs.gitlab.com/user/project/merge_requests/methods/) Options: "Merge commit", "Merge commit with semi-linear history", "Fast-forward merge"; API `merge_method`: `merge`, `rebase_merge`, `ff`.
- Semi-linear and fast-forward: "you can merge only when your source branch is up-to-date with the target branch". Otherwise the status is `need_rebase` and the caller must rebase first (`PUT .../rebase`, `202`, then poll `include_rebase_in_progress`), unless automatic rebase is on: "GitLab automatically rebases the source branch onto the target branch at merge time when the source branch is behind the target branch." (flag 18.0, "Generally available in GitLab 19.2"; "Does not re-run CI/CD pipelines on the rebased result.")
- Squash: the caller can pass `squash`, bounded by the project `squash_option` ("One of `never`, `always`, `default_on`, or `default_off`"):
  > "**Do not allow**: Squashing is never performed, and the user cannot change the behavior." / "**Allow**: Squashing is off by default, but the user can change the behavior." / "**Encourage**: Squashing is on by default, but the user can change the behavior." / "**Require**: Squashing is always performed, and the user cannot change the behavior."
  To merge "as the project would", read the MR's "`squash_on_merge` | If `true`, commits are squashed on merge." GraphQL: "`squash` ... Project settings may override this value. Use `squash_on_merge` instead to take project squash options into account."; `defaultMergeCommitMessage`, `defaultSquashCommitMessage`.
- Source branch deletion: MR attributes `should_remove_source_branch` and "`force_remove_source_branch` | If `true`, the project settings force the deletion of the source branch after merge."
- Reading the settings: `GET /projects/:id` with "Any default role on a project" (B.3; per-field role not documented).

**Does the server re-evaluate mergeability at merge time? Yes.** Documented by the `405` ("The merge request cannot merge.") and `422` rows. The `master` source shows the checks in order: SHA-required check, then `unauthorized! unless merge_request.can_be_merged_by?(current_user)`, then `check_sha_param!`, then:
> `elsif merge_request.mergeable?` → `execute_immediate_merge!` / `else not_allowed!`, and inside: `render_api_error!('Branch cannot be merged', 422) unless merge_request.mergeable?` ... `render_api_error!('Branch cannot be merged', 422) unless merge_request.merged?`
(https://gitlab.com/gitlab-org/gitlab/-/blob/master/lib/api/merge_requests.rb). When no `sha` is sent the service uses `sha: params[:sha] || merge_request.diff_head_sha`. GraphQL: "In GitLab 16.5, the merging happens asynchronously. This results in `mergeRequest` and `state` not updating after a mutation request".

**Merge trains enabled.** Premium, Ultimate.
> "Routing `auto_merge` requests to the merge train on projects with merge trains enabled changed in GitLab 19.1 ... The merge request is added to the merge train instead of merging directly."
> "By default, if you have permission to merge, you can bypass the merge train. Enforcement requires every merge request to go through the train." (19.2 flag, GA 19.3; levels `ALLOW_BYPASS`, `ENFORCE_FOR_ALL_USERS`, `ENFORCE_WITH_OWNER_OVERRIDE`)
> "If merge train enforcement is enabled, any tool that calls the merge requests API without `auto_merge=true` receives a `405 Method Not Allowed` response."
A direct merge on a train project, when allowed, is the "merge immediately" path: "The merge train pipelines for all other merge requests on the train are canceled." The dedicated route is `POST /projects/:id/merge_trains/merge_requests/:merge_request_iid`.

**Scope and role.** Scope `api` (non-GET; A.1), or fine-grained "Merge Request: Merge". Role: Developer on unprotected targets, otherwise the protected branch "Allowed to merge" list ("Only Maintainers and higher roles can merge into the default branch." by default). Auto-merge prerequisites: "You must have the Developer, Maintainer, or Owner role for the project."

#### C.2 Approve a known version without comment

`POST /projects/:id/merge_requests/:merge_request_iid/approve`. **All tiers, including Free, per the docs from 19.2**; all offerings. Docs for 16.0 to 19.1 mark it Premium ("Moved to GitLab Premium in 13.9." in 16.0 to 16.10; page tier "Premium, Ultimate" in 16.9 to 19.1; see B.6). https://docs.gitlab.com/api/merge_request_approvals/#approve-merge-request

Versions: `sha` and `approval_password` are in the 16.0 archive ("If it does not match, the response code is `409`."; "Current user's password. Required if **Require user password to approve** is enabled in the project settings."). The sentence "Always fails if the group or self-managed instance is configured to force SAML authentication." is first documented in 17.1. The diff-changed `409` paragraph is in `master` only (absent up to 19.5).

> "Approves the specified merge request. The currently authenticated user must be an eligible approver."
> "The `sha` parameter ensures you're approving the current version of the merge request. If defined, the value must match the merge request's HEAD commit SHA. A mismatch returns a `409 Conflict` response."
> "Changing the target branch can change the diff without changing the HEAD commit. If the diff changed since a version of the merge request with that `sha`, the approval also returns a `409 Conflict` response. To approve, wait for the next commit to the source branch, or review the current diff and approve without `sha`."

| Attribute | Required | Description (verbatim) |
|---|---|---|
| `id` | Yes | "The ID or URL-encoded path of a project." |
| `merge_request_iid` | Yes | "The IID of the merge request." |
| `sha` | No | "The `HEAD` of the merge request." |
| `approval_password` | No | "Current user's password. Required if **Require user re-authentication to approve** is enabled in the project settings. Always fails if the group or GitLab Self-Managed instance is configured to force SAML authentication." |

Success is `201 Created` with the approval state. The call posts no comment: the documented body has no note parameter. (The `master` source also accepts an undocumented `publish_review` boolean, "If `true`, submits pending review comments"; omitted, nothing is published.) Failure when not eligible: the source ends with `unauthorized! unless result.success?` (`401`). Removal: `POST .../unapprove`.

**Re-authentication setting.** **Premium, Ultimate** (tier of the approval settings page); set by a Maintainer in the project's approval settings, with the prerequisite "This setting is only available on top-level groups." https://docs.gitlab.com/user/project/merge_requests/approvals/settings/#require-user-re-authentication-to-approve
> "You can force potential approvers to first authenticate with SAML or a password."
> "Requiring re-authentication by using SAML authentication for GitLab.com groups introduced in GitLab 16.6 with a feature flag named `ff_require_saml_auth_to_approve`. ... Self-Managed instances introduced in GitLab 16.7 ... Enabled ... by default in GitLab 16.8 ... Feature flag removed in GitLab 18.3"
With the setting on, an API approval needs the user's password in `approval_password`; where SAML is forced it "Always fails", so **API approval is impossible** for those users. `require_reauthentication_to_approve` is readable from `GET /projects/:id/approvals` (Premium, Ultimate); the MR approvals response still exposes the deprecated `require_password_to_approve` on Enterprise Edition.

**Can authors approve their own MR?** Premium, Ultimate setting; default is no.
> "By default, the creator of a merge request (author) cannot approve it." (`merge_requests_author_approval`: "If `true`, authors can self-approve their own merge requests.")
> "By default, the Git author and Git committer of each commit can approve a merge request." unless "Prevent approvals by users who add commits" is on.
Instance (Self-Managed, Dedicated; Premium, Ultimate) and top-level group settings can lock these. The per-MR answer is `user_can_approve` (REST, all editions) or `userPermissions.canApprove` (GraphQL).

**Role.** "Approve merge requests" is ticked for Planner, Reporter, Security Manager, Developer, Maintainer, Owner, with: "Approval from Planner and Reporter roles is available only if enabled for the project." Eligibility detail (Premium/Ultimate rules page): "To be eligible as an approver for your project, a user must be a direct member of at least one of the following: Your project. Your project's group. ..." Free: "all users with at least the Developer role".

**Scope.** `api`, or fine-grained "Merge Request: Approve". The `master` GraphQL mutation reference lists no merge request approval mutation (the `mergeRequest*` mutations are Accept, Create, RequestChanges, DestroyRequestedChanges, ReviewerRereview, SetAssignees, SetDraft, SetLabels, SetLocked, SetMilestone, SetReviewers, SetSubscription, Update, UpdateApprovalRule and a few others), and no `approveMergeRequest` or `mergeRequestApprove` appears in any sampled version from 16.0 to 19.5. Approval is documented for REST only.

**Later pushes.** Premium, Ultimate settings.
> "By default, an approval on a merge request is removed when you add more changes after the approval." ("Remove all approvals when commits are added to the source branch"; `reset_approvals_on_push`)
> "GitLab uses `git patch-id` to identify diffs in merge requests. ... When you push new changes to a merge request, the `patch-id` is evaluated against the previous `patch-id` to determine if the approvals should be reset. This enables GitLab to make better reset decisions when you perform commands like `git rebase` or `git merge <target>` on a feature branch."
> "**Remove approvals by Code Owners if their files changed**: If a Code Owner approves a merge request, and a later commit changes files they are a Code Owner for, their approval is removed." (`selective_code_owner_removals`, requires `reset_approvals_on_push` false)
> "send the `sha` attribute when you approve the merge request immediately after creating it. GitLab uses the `sha` to record the approved version even though no diff exists yet, so a later push doesn't reset the approval."
Whether approvals reset on push on the Free tier is not stated (Unverified).

---

### Differences between GitLab.com and Self-Managed that matter

| Topic | GitLab.com | Self-Managed |
|---|---|---|
| Version | One current version; the docs snapshot notes features up to 19.8. | Chosen by the organization. Anything dated above may be missing; feature flags "disabled by default" stay off unless an administrator enables them. |
| Edition | Enterprise Edition. | May be Community Edition: `/approvals` then returns only `approved`, `approved_by`, `user_can_approve`, `user_has_approved`, and `approved` means "at least one approval exists". |
| API base | `https://gitlab.com/api/v4`, `/api/graphql`. | Per organization; may include a relative URL root (`https://example.com/gitlab`). |
| OAuth application | One application registered on GitLab.com serves all GitLab.com users. | Must exist on each instance; user-owned applications can be switched off by the administrator; GitLab pre-creates applications only for `glab`, VS Code and JetBrains (19.6). |
| OAuth token lifetime | 2 hours. | 2 hours by default; administrator can set ≥300 seconds (19.1). |
| PAT lifetime | 365 days maximum by default. | Administrator can remove the expiry requirement, or set a maximum (Ultimate); tokens beyond it are revoked. |
| PAT kill switches | Group Owner, for enterprise users only (Premium/Ultimate). | Administrator, instance-wide "Disable access tokens" (Premium/Ultimate, 17.3). |
| Fine-grained PAT | Available (GA 19.2). Group enforcement blocks legacy PATs on that group. | Needs 19.2 (beta 18.10). Instance enforcement stops creation of legacy PATs. |
| SSO | Group SAML SSO; "SSO enforcement does not apply to API requests"; Git-related API endpoints can be enforced. | Instance SAML is a different feature (`integration/saml`); approval re-authentication "Always fails" when SAML is forced. |
| Rate limits | Plan-based (Free: 5,000/hour, 100/minute API burst) plus current limits. | "disabled by default"; whatever the administrator sets. |
| Guest visibility of MRs | Public projects only. | Public and internal projects. |
| To-do actions `review_approved`, `review_changes_requested` | Flag `ordered_review_decisions` "enabled on GitLab.com". | "disabled by default on GitLab Self-Managed and GitLab Dedicated". |
| `sha` required on merge | Group setting, off by default. | Was on by default for groups created in 19.2.0 to 19.2.5 and 19.3.0 to 19.3.1. |
| Status value names | Current names. | Old instances return `blocked_status`, `external_status_checks`, `broken_status`, `policies_denied`; very old ones (before 15.6) have no `detailed_merge_status`. |
| Protected branch access level `60` | Not applicable. | "`60`: Administrator - Valid for GitLab Self-Managed only." |

### Tier-dependent features

| Feature | Free | Premium | Ultimate | Notes |
|---|---|---|---|---|
| List/read MRs, `detailed_merge_status`, reviewers, discussions, pipelines, jobs, to-dos | Yes | Yes | Yes | |
| Approve / unapprove via API, `GET .../approvals` | Yes per docs from 19.2; marked Premium in docs 16.0 to 19.1 | Yes | Yes | Free approvals are "optional and don't prevent merging" |
| Required approval rules, `approvals_required`/`approvals_left` meaning, status `not_approved` | No | Yes | Yes | CE returns no such attributes |
| `GET .../approval_state`, `GET /projects/:id/approvals`, approval rules endpoints | No | Yes | Yes | |
| Approval settings (author self-approval, committers, reset on push, Code Owner reset, re-authentication) | No | Yes | Yes | |
| Code Owners, group approvers, `approver_ids[]` filter | No | Yes | Yes | |
| "Request changes" review outcome | Yes | Yes | Yes | first documented 16.9 |
| Merge blocked by a change request (`requested_changes` blocking) | No | Yes | Yes | flag 16.11, default 17.2, GA 17.3 |
| Merge request dependencies (`blocks`, `merge_request_blocked`) | No | Yes | Yes | enforced on the dependent MR's project |
| Stacked merge requests, retargeting on merge | Yes | Yes | Yes | stacks 19.1 |
| Auto-merge | Yes | Yes | Yes | GA 17.7 (enhanced) |
| Merge trains and their API | No | Yes | Yes | |
| External status checks | No | No | Yes | |
| Security policy statuses, `locked_paths`, `locked_lfs_files`, `jira_association_missing`, `title_regex` | Not checked | Not checked | Not checked | tiers of the underlying features were not looked up |
| Protected branch access by user/group (`user_id`, `group_id`) | No | Yes | Yes | custom role `member_role_id`: Ultimate |
| Group webhooks | No | Yes | Yes | project webhooks: all tiers, Maintainer |
| SAML SSO for groups, IP restriction, disable PATs (enterprise users / instance) | No | Yes | Yes | |
| Maximum PAT lifetime setting | No | No | Yes | Self-Managed, Dedicated |
| Project access tokens on GitLab.com | No | Yes | Yes | "GitLab Self-Managed: Free, Premium, and Ultimate." |
| GitLab.com sustained API limit per user | 5,000/h | 15,000/h (not yet in effect) | 25,000/h (not yet in effect) | |

### Unverified

Claims for which no primary source statement was found, with what was searched.

1. **No group-level control over which OAuth applications a GitLab.com member may authorize.** Searched `doc/user/group`, `doc/user/enterprise_user`, `doc/user/profile`, `doc/integration`, `doc/administration/settings`, `doc/security` for "OAuth application", "authorized applications", "third-party application". Only the instance setting "User OAuth applications" (registration, Self-Managed/Dedicated) was found. Absence of documentation is not proof of absence.
2. **Default value of "User OAuth applications" on Self-Managed.** The setting page does not state a default; the settings API example shows `"user_oauth_applications": true`.
3. **Redirect URI rules for native apps** (custom schemes, loopback addresses). Searched `api/oauth2.md`, `integration/oauth_provider.md`, `api/applications.md`, `api/user_applications.md` for "localhost", "loopback", "127.0.0.1", "custom scheme", "native". Only "For development, GitLab allows insecure HTTP redirect URIs" was found.
4. **Whether the device authorization grant returns a refresh token**, and whether it must be enabled per application. The example response has none; the only hint of a per-application switch is "If the application has **Device authorization grant** turned on" in the fine-grained OAuth section.
5. **Whether the 400-day PAT flag (`buffered_token_expiration_limit`) is enabled on GitLab.com.** Docs say "Disabled by default" and "not available on GitLab Dedicated" only.
6. **Whether merging through the REST API counts as "Git activity" under "Enforce SSO-only authentication for Git and Dependency Proxy activity".** The docs give only "creating or deleting a branch, commit, or tag" as examples.
7. **CORS behaviour of `/api/v4` and `/api/graphql`.** Not documented; only `/oauth` endpoints are.
8. **Role required to read `GET /projects/:id/protected_branches` on versions before `master`.** The docs page states none; only the `master` source (`authorize_read_code!`) was read.
9. **Role required per project attribute** (`merge_method`, `squash_option`, `only_allow_merge_if_pipeline_succeeds`, ...). Docs say only "Any default role ... to read the project's properties" and "fields returned ... vary based on the permissions".
10. **Exact `detailed_merge_status` when a pipeline is required and none exists.** Docs say the MR "cannot merge"; they do not name the value. `ci_must_pass` is an inference.
11. **Exact release of each `detailed_merge_status` value and each `MergeRequestReviewState` value.** Only "first documented in" (REST, every minor 16.0 to 19.5) and "first sampled" (GraphQL, sampled versions) are established. Versions before 16.0 are not hosted on `archives.docs.gitlab.com` (403) and were not checked.
12. **When `scope=reviews_for_me` shipped.** No history note; first documented in 18.4. It may have worked earlier undocumented.
13. **Reliability of `detailed_merge_status` in list responses beyond the documented caveat.** The `master` source caches rendered list items (`render_merge_requests(..., ttl: 8.hours)` with a cache context of user, `merge_status`, labels, assignees, reviewers). Whether a stale `detailed_merge_status` can be served after a pipeline or approval change was not established from docs.
14. **Meaning of `blocking_discussions_resolved`.** The docs text ("If `true`, all discussion threads in the merge request must be resolved before merging.") reads as the rule rather than the state. Not clarified by any other page.
15. **Unit of `changes_count`.** Docs say "the number of changes made on the merge request"; that it counts files is an inference from the stacked MR page ("the number of changed files, additions, and deletions") and the cap wording, not a doc statement.
16. **Wording and stability of system notes** for draft/ready, review requested, changes requested, approvals. No docs page lists them; only the note categories and the format "`<Author> <action> <time ago>`" are documented.
17. **Reviewer state after a re-request on older versions, and on GitLab.com.** Docs are silent; only the `master` service file was read (`state: :unreviewed`, approval removed).
18. **Author self-approval and approval reset on push on the Free tier.** The settings are documented as Premium/Ultimate; Free behaviour is not stated ("By default, an approval ... is removed when you add more changes" sits under a Premium/Ultimate block).
19. **Automatic retargeting version.** The section has no history note. Only "up to four open merge requests" and the delete-as-part-of-merge condition are documented.
20. **Scope needed for `GET /todos`** is not stated on the To-Do page; `read_api` follows from the general rule ("most endpoints accept the `read_api` scope only for `GET` and `HEAD` requests").
21. **GraphQL subscriptions (real-time updates over WebSocket).** Not mentioned in `doc/api/graphql`; no claim is made about their existence or stability.
22. **Whether `POST .../approve` and `GET .../approvals` work on the Free tier (or Community Edition) before 19.2.** The API docs marked them Premium from 16.0 to 19.1 and "all tiers, including Free" from 19.2, with no history note. The routes exist outside `ee/` in the source at `v13.9.0-ee` and `v16.0.0-ee`, and the user docs say Free users with the Developer role can approve. Runtime behaviour was not tested, by rule.
23. **Whether `approved_by[].approved_at`, `user_can_approve`, `user_has_approved` are returned by versions older than the docs that first list them** (18.4 and 19.5).
24. **Release post offering line for "Request changes" (16.9).** The post as served reads "Offering: GitLab Self-Managed"; whether GitLab.com was omitted by the page conversion was not checked.

---

<!-- Reference links used in Part A -->

[schema]: https://docs.github.com/public/fpt/schema.docs.graphql
[openapi]: https://github.com/github/rest-api-description/blob/main/descriptions/api.github.com/api.github.com.json
[pat]: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
[pat-policy]: https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization
[pat-sso]: https://docs.github.com/en/enterprise-cloud@latest/authentication/authenticating-with-single-sign-on/authorizing-a-personal-access-token-for-use-with-single-sign-on
[sso]: https://docs.github.com/en/enterprise-cloud@latest/authentication/authenticating-with-single-sign-on/about-authentication-with-single-sign-on
[saml-apps]: https://docs.github.com/en/enterprise-cloud@latest/apps/using-github-apps/saml-and-github-apps
[scopes]: https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps
[oauth-user]: https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/authorizing-oauth-apps
[oauth-dev]: https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps
[oauth-restrict]: https://docs.github.com/en/organizations/managing-oauth-access-to-your-organizations-data/about-oauth-app-access-restrictions
[oauth-priv]: https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/privileged-oauth-apps
[diff]: https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps
[limit-req]: https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/limiting-oauth-app-and-github-app-access-requests-and-installations
[app-user]: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-with-a-github-app-on-behalf-of-a-user
[app-install]: https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party
[app-perms]: https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app
[app-perm-table]: https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps
[uat-endpoints]: https://docs.github.com/en/rest/authentication/endpoints-available-for-github-app-user-access-tokens
[uat-gen]: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-user-access-token-for-a-github-app
[fgpat-endpoints]: https://docs.github.com/en/rest/authentication/endpoints-available-for-fine-grained-personal-access-tokens
[fgpat-perms]: https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens
[rest-auth]: https://docs.github.com/en/rest/authentication/authenticating-to-the-rest-api
[gql-calls]: https://docs.github.com/en/graphql/guides/forming-calls-with-graphql
[gql-rate]: https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api
[gql-cl]: https://docs.github.com/en/graphql/overview/changelog/2026
[rest-pulls]: https://docs.github.com/en/rest/pulls/pulls
[rest-reviews]: https://docs.github.com/en/rest/pulls/reviews
[rest-checks]: https://docs.github.com/en/rest/checks/runs
[cl-api-version]: https://github.blog/changelog/2026-03-12-rest-api-version-2026-03-10-is-now-available/
[rest-stacks]: https://docs.github.com/en/rest/pulls/stacks
[rest-search]: https://docs.github.com/en/rest/search/search
[rest-notif]: https://docs.github.com/en/rest/activity/notifications
[rest-rate]: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
[rest-best]: https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api
[rest-breaking]: https://docs.github.com/en/rest/about-the-rest-api/breaking-changes
[search-q]: https://docs.github.com/en/search-github/searching-on-github/searching-issues-and-pull-requests
[rulesets]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
[rules-avail]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
[protected]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
[status-ref]: https://docs.github.com/en/pull-requests/reference/status-checks
[checks-trouble]: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks
[commenting]: https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/commenting-on-a-pull-request
[approve]: https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews
[dismiss]: https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/dismissing-a-pull-request-review
[request-review]: https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/requesting-a-pull-request-review
[reviews-ref]: https://docs.github.com/en/pull-requests/reference/pull-request-reviews
[pr-merges]: https://docs.github.com/en/pull-requests/reference/pull-request-merges
[merging]: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request
[merge-methods]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github
[automerge]: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request
[mq]: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request-with-a-merge-queue
[mq-manage]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue
[stack-about]: https://docs.github.com/en/pull-requests/get-started/about-stacked-prs
[stack-ref]: https://docs.github.com/en/pull-requests/reference/stacked-pull-requests
[stack-merge]: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-stacked-pull-requests
[stack-tools]: https://docs.github.com/en/pull-requests/reference/use-other-tools-with-stacked-pull-requests
[events]: https://docs.github.com/en/integrations/how-tos/using-github-event-streams
[webhooks]: https://docs.github.com/en/webhooks/types-of-webhooks
[cl-fgpat-ga]: https://github.blog/changelog/2025-03-18-fine-grained-pats-are-now-generally-available/
[cl-merge-method]: https://github.blog/changelog/2025-03-24-enterprise-custom-properties-enterprise-rulesets-and-pull-request-merge-method-rule-are-all-now-generally-available/
[cl-pkce]: https://github.blog/changelog/2025-07-14-pkce-support-for-oauth-and-github-app-authentication/
[cl-gql-limits]: https://github.blog/changelog/2025-09-01-graphql-api-resource-limits/
[cl-block-admins]: https://github.blog/changelog/2025-12-01-block-repository-admins-from-installing-github-apps-now-generally-available/
[cl-app-requests]: https://github.blog/changelog/2026-01-12-controlling-who-can-request-apps-for-your-organization-is-now-generally-available/
[cl-test-merge]: https://github.blog/changelog/2026-02-19-changes-to-test-merge-commit-generation-for-pull-requests/
[cl-merge-status]: https://github.blog/changelog/2026-03-05-quick-access-to-merge-status-in-pull-requests-in-public-preview/
[cl-stack-preview]: https://github.blog/changelog/2026-07-30-stacked-pull-requests-are-now-in-public-preview/
[cl-oauth-refresh]: https://github.blog/changelog/2026-08-14-multiple-redirect-uris-and-token-refresh-for-oauth-apps/
[cl-async]: https://github.blog/changelog/2026-10-01-github-async-merge-api-generally-available/
[cl-stack-ga]: https://github.blog/changelog/2026-10-06-stacked-pull-requests-generally-available/
[cl-app-least]: https://github.blog/changelog/2026-10-13-github-app-improvements-for-least-privilege-and-management/
[cl-events]: https://github.blog/changelog/2026-11-17-github-event-streams-is-now-in-preview/
[cl-expiring]: https://github.blog/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/
[cl-retarget]: https://github.blog/changelog/2020-05-19-pull-request-retargeting/
