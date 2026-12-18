# Daymux

Daymux helps you choose what to start the day with and what to pick back up after a meeting.

## Language

**Device**

A phone or computer on which a person uses Daymux.

**Host machine**

A machine on which T3 Code threads run. It is not necessarily a **device**.

**Reference service**

A service a person actually uses, named so that scenarios can be checked. Replacing it does not change what Daymux must do.
_Avoid_: supported service, required service

**Example service**

A service cited to illustrate a capability, with no commitment to cover it.

**Origin account**

The account through which Daymux received an **item**. Any action on the item goes through it.

**Pull request**

A proposed code change submitted for review, whatever the code platform calls it.
_Avoid_: merge request

**Own pull request**

A **pull request** authored by one of a person’s accounts, including those their agents open under it.

**Review request**

A **request** to review a **pull request**, addressed to a person by name. It ends when they submit a review, when it is withdrawn, or when the pull request is merged or closed.

**Pending step**

What a **pull request** is waiting for and from whom, inferred by Daymux from its state at the source. It can wait for the person, for someone else, for automation or for another pull request.
_Avoid_: next action, status, turn, wait

**Open discussion**

A review thread on a **pull request** that is not resolved at the source, whoever wrote it.
_Avoid_: open comment

**Stacked pull request**

A **pull request** built on another pull request that is not yet merged.

**Mergeable**

Said of an **own pull request** the person can merge now: the platform allows it, no check is running or unknown, no **open discussion** or change request remains, it is not a draft and no unmerged pull request sits below it. A failed check the platform does not require leaves it mergeable.
_Avoid_: green

**Local archive**

All content received from Daymux’s sources and readable offline on a device, including items already handled. Each device has its own archive.

**Personal entry**

Text a person writes or copies into Daymux themselves, or a choice they record there. In a **context note**, the entry includes the passages copied by hand. The preview of an **item** shown beside it is not part of it.

**Stage**

A change to Daymux that makes at least one use possible or improves it. Its benefit can be verified even if no other stage follows.

**Personal priority**

A preference for Daymux to cover one use before another. On its own it does not create a **use dependency**.

**Use dependency**

A link between two uses where one cannot succeed without a result that only the other can provide.

**Request**

An action or reply expected from a person, whether or not they have chosen to make it a **task**.

**Task**

An action one chooses to carry out. It can exist without a **request**, a **planned day** or a **deadline**.

**Planned day**

The day chosen to carry out a **task**, independent of any **deadline**.

**Today’s task**

A **task** whose **planned day** is today. A **deadline** today is not enough to make it a today’s task.

**Deadline**

A latest date received with a **request** or set for oneself on a **task**.

**Moot task**

A **task** whose only reason for existing disappeared before it was done. It counts neither among the tasks to do nor among the tasks done.

**Item**

A piece of content received from one of Daymux’s sources, such as an email, a calendar event, a ticket, a pull request or a thread.

**Topic**

What a person chooses to follow across several tools. It exists only if they create it and carries the name they give it.
_Avoid_: subject, project, folder

**Membership**

The belonging of an **item** or a **task** to a **topic**, always chosen by the person. One item can have several memberships, each independent of the others.
_Avoid_: attachment

**Source link**

An explicit link between two **items**, provided by a source, such as a pull request that resolves a ticket. It lets Daymux suggest a **membership** without creating it.
_Avoid_: reference

**Context note**

Text a person writes for a **topic**, for example the decision taken. A topic has at most one and Daymux never writes in it.

**Next action**

A **task** a person designates to move a **topic** forward. A topic has at most one and may have none. The term does not cover what Daymux infers from the state of an **item**.

**Module**

A part of the home screen that presents a selection of items according to display rules. It adds neither a source nor a behavior to Daymux.

**Workspace**

A named, ordered set of **modules** belonging to one person. It owns none of the items it displays.
_Avoid_: shared space, team space

**Theme**

A set of appearance settings applied to all of Daymux, independent of **workspaces**.

**Slot to fill**

A place left in a **module**’s display rule for a value that is not yet chosen or no longer is.

**Template**

A copy of a **theme**, a **module** or a **workspace** handed to another person, with nothing specific to its author and no link to the original.
_Avoid_: model, shared configuration
