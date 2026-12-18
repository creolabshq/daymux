# What Google Calendar and iCloud let Daymux do with an event

Research for [What do Google Calendar and iCloud let Daymux do with an event?](https://github.com/creolabshq/daymux/issues/28). Pages read on **2026-12-18**. Public documentation only: no sign-in, no account data, no API call with credentials.

The rules being checked are those of [Quelles actions sur un rendez-vous doivent rester dans Daymux ?](https://github.com/creolabshq/daymux/issues/9#issuecomment-7853241481) and the access rules of [Quels services et appareils faut-il prendre en charge à chaque étape ?](https://github.com/creolabshq/daymux/issues/6#issuecomment-7852749863).

## How to read this document

- The first four sections are the answer. Parts A and B hold the evidence: every claim there carries a source link and a verbatim quote.
- Each claim in Parts A and B is labelled. **Documented** means the provider states it. **Standard only** means a standard defines it and Apple does not confirm that iCloud behaves that way. **Inferred** follows from documented facts. **Unverified** has no primary source.
- "Leads" in Parts A and B are the assumptions the research started from. Each part ends with the places where the documentation contradicted them.
- The quotes were checked by script against the saved pages. Seven pages carrying the most consequential claims were fetched a second time, independently, and matched: the calendar list reference, the `events.patch` reference, the quotas guide and the app audience page at Google; the delegated access article, the event store access article and the external identifier page at Apple.
- Section numbers cited inside a part refer to that part.

## Answer in brief

Reading needs read access everywhere. Only the reply needs write access.

| Check | Google Calendar, on Mac, Windows PC and iPhone | iCloud, on Mac and iPhone | iCloud, on Windows PC |
| --- | --- | --- | --- |
| Reply to an invitation, for one occurrence or the series, and change it later | Yes, with write access. The reply is a writable field. Google gives no example for one occurrence or a series: both follow from its rules on occurrences. | An app cannot send a reply. On iPhone, a system screen shown inside the app lets the person reply. A native Mac app has no such screen. | Only through a route Apple does not document. |
| Tell my calendars from shared or subscribed ones | Mine is recognisable: the primary calendar, and a secondary calendar whose data owner is the account. No field tells a calendar subscribed by address or a holiday calendar from one a person shared. | Subscribed, birthdays and read-only calendars are recognisable. A calendar shared with me that I can edit looks exactly like mine. | Defined by a standard. Apple does not confirm it for iCloud. |
| A video-call link designated by the calendar | Yes, for Google Meet and for providers integrated with Google Calendar. A link pasted in the place or the description is plain text. | None that an app can read. Apple's own Calendar stores a FaceTime link in the place field. | A standard property exists. Unconfirmed for iCloud. |
| The marker saying an event leaves me free | Yes. Busy when absent. The value belongs to each account's copy of the event. | Yes when the calendar supports it. Otherwise the value is "not supported". | Defined by a standard. |
| Cancelled: kept and marked, or removed | Kept and marked for an unstated time. Google gives "cancelled" and "deleted" the same state and no field says who cancelled. A cancelled occurrence of a series stays for the life of the series. | A cancelled status exists. Apple does not say whether iCloud keeps a cancelled invitation or removes it. Changes arrive without saying what changed. | Defined by a standard, which does not settle "kept or removed" either. |
| Several events form one series | Yes. Each occurrence names its series and its original start. | Yes. All occurrences share one identifier and each keeps its original date. | Defined by a standard. |
| A link that opens the event in the calendar | Yes, to Google Calendar on the web. Nothing documented for the Google Calendar app, nor for choosing which signed-in account opens it. | No link. On iPhone the system screen shows the event inside the app. On Mac a scripting command reveals the event in Calendar once the person allows it. | None. |
| The same event received through two accounts | Yes between Google accounts: one identifier is shared by every copy. An occurrence needs that identifier plus its original start. | An identifier exists. Apple does not state that it equals the one Google exposes, so matching Google with iCloud is unconfirmed. | The standard identifier. |

## Access routes

### Google Calendar

One route for all three devices: Google's web API, authorized in the system browser.

- **Read.** The narrowest scopes are `calendar.calendarlist.readonly` with `calendar.events.readonly`. Part A, section A.
- **Write, for the reply only.** `calendar.events.owned` covers the calendars the account owns. Part A, section 1.
- **Reading events is a sensitive scope.** While the app is unverified, each person sees a warning screen and at most 100 people can ever authorize it. In "Testing" status every authorization expires after seven days, so the app has to be published. The "Personal" registration type needs no verification but accepts only the Google account that created it, which rules it out for bringing several accounts together. Verification needs a homepage on an owned domain, a privacy policy and a demo video per client, and takes from ten days to several months. Part A, sections C and D.
- **An organization can refuse.** The administrator of a Google Workspace account can block third-party access to Calendar. Daymux then sees an access refused, as already planned for. Part A, section E.
- **Adding write access later.** A desktop client cannot add a scope to an existing authorization. It asks again for everything. Google's sign-in library for iPhone and Mac can add one. After verification, a new scope means a new review. Part A, sections C and F.
- **Learning of changes.** Push needs a public server. Without one, Daymux polls, and each poll returns only what changed, deletions included. The published limits are far above what one person with several accounts needs. Part A, section G.
- **Two dated changes.** From 2027-02-01 a tool driven by an AI model must go through Google's own MCP servers instead of the web API. From 2027-04-01 usage tiers apply. A dashboard that only reads and shows events is outside the first rule. The same contract forbids keeping data once a tool is disconnected or its access revoked. Whether that binds a non-AI dashboard, and what it means for events kept read-only after an account is withdrawn, is a legal question. Part A, section H.

### iCloud

No single route covers the three devices.

- **Mac and iPhone: the device's calendar store.** One permission, asked once, gives read and write on every calendar of every account set up on the device, iCloud or not. There is no read-only level and no per-account grant. A Google account added to the device's settings is returned too, so the same Google event can arrive twice. Nothing in the store says "this account is iCloud". Part B, section 1.2.
- **Windows PC: an app-specific password.** It needs two-factor authentication, opens mail, contacts and calendars together with no narrower setting, and is revoked whenever the Apple Account password changes. Apple documents the password and nothing about the calendar service behind it: no address, no feature list. Part B, section 1.4.
- **Delegated authorization exists but is closed.** Since October 2025 Apple lets "supported third-party apps" be authorized without a password. How an app becomes supported is not public. Part B, section 1.5.
- **Ruled out or not an interface.** A public calendar link is read-only, per calendar, and already excluded as a workaround. iCloud for Windows only feeds classic Outlook. Part B, sections 1.6 and 1.7.

## How the decided rules hold

### Replying to an invitation

Decided: Daymux sends my reply, for this occurrence or for all of them, with write access on the origin account. Without it, Daymux gives the link to the event, or names the calendar and the account when there is no link.

- **Google Calendar: holds.** With write access the reply is sent from Daymux and can be changed later. An event created automatically from an email is not an invitation and takes no reply. Asking for write access after the first connection means authorizing again on Mac and Windows PC.
- **iCloud: does not hold.** No documented route lets an app send a reply. An iCloud account therefore always falls under "without write access", and since iCloud gives no link either, Daymux names the calendar and the account. On iPhone only, a system screen opened from Daymux lets the person reply without leaving it.

### Which calendars are mine

Decided: my calendars are always included. A calendar shared with me or subscribed is read only if I include it, and nothing from it is kept until then. An event occupies my time only on one of my calendars.

- **Google Calendar: holds.** "Mine" is the primary calendar or a secondary calendar whose data owner is the account. Being a manager of a calendar is not enough: Google says so. Everything else waits for my choice.
- **iCloud: holds only in part.** A calendar a colleague shared with me with editing rights cannot be told from mine. Applied as written, the rule would include it without asking, keep its events and let them occupy my time.

### A video-call link designated by the calendar

Decided: "Join" appears only when the calendar itself designates a video-call link. Otherwise the links are listed and Daymux does not guess.

- **Google Calendar: holds**, for Google Meet and for providers integrated with Google Calendar. A Zoom link pasted in the place field is listed without "Join".
- **iCloud: "Join" never appears.** No field readable by an app designates a call, including for a FaceTime link that Apple's Calendar itself joins. Every iCloud event lists its links.

### The marker saying an event leaves me free

Decided: an event marked free does not occupy my time.

- **Google Calendar: holds.** The marker is read on the copy of the account being shown, so one meeting can be busy in one account and free in another. Google also has typed events: a working location never blocks time, focus time and out of office always do.
- **iCloud: holds where the calendar supports the marker.** When the value is "not supported", the rule needs a default. Busy is the cautious one.

### Cancelled events

Decided: while the calendar keeps a cancelled event, Daymux shows it as cancelled. Once the calendar deletes it, Daymux erases it at once.

- **Google Calendar: the two cases cannot be told apart.** An event cancelled by its organizer and an event I removed both arrive as "cancelled", Google asks apps to drop them, and it stops returning them after an unstated time. Only a cancelled occurrence of a series is a lasting, documented state.
- **iCloud: the rule applies as written, with no promise about which case occurs.** Apple does not say whether a cancelled invitation stays. The device reports that something changed, never what, so a disappearance is found only by comparing with what Daymux stored. It cannot be told from a deletion or from a move to another calendar.

### Events forming one series

Decided: each occurrence is an item, and the next occurrence shows what earlier ones left open. This relies on the calendar stating the series.

- **Both services: holds, with read access.**
- **One edit breaks it at both.** Changing "this and following events" commonly ends the series and starts another with no documented link between the two. Apple's specification adds that replies are reset. This is the case already decided for a meeting recreated by its organizer: nothing carries over, and a new request can appear.

### A link that opens the event

Decided: without write access Daymux gives the link, or names the calendar and the account when there is none.

- **Google Calendar: the link exists** and opens the web calendar. With several Google accounts signed in to one browser, nothing documented makes it open with the right one.
- **iCloud: there is never a link.** The branch "names the calendar and the account" is the normal case. On iPhone the system screen can show the event inside Daymux. On Mac a scripting command reveals it in Calendar after the person consents.

### Two of my addresses invited to the same event

Decided: the event shows once and each invited address keeps its own reply.

- **Between Google accounts: holds.** The shared identifier is exposed with read access. Replies, the free marker and local edits differ per copy by design.
- **Between Google and iCloud: unconfirmed.** It works only if the identifier Apple's store returns is the standard one Google exposes. Apple does not say so. If it is not, the event shows twice.
- **Within the device's calendar store, Apple documents duplicates** for an event I am invited to that also sits in a calendar shared with me. Both copies carry the same identifier.

## Consequences for the order of stages

1. **A read-only Google agenda can come first, alike on the three devices.** Its outside prerequisite is a published Google registration. No verification is needed while fewer than 100 people have ever authorized it, at the cost of a warning screen at each connection.
2. **Verification by Google is a prerequisite of any stage that opens Daymux to other people.** It takes ten days to several months and starts again when a scope is added.
3. **iCloud on Mac and iPhone is a separate step from Google.** The route differs, the permission covers every calendar on the device with write included, and its scenarios differ: no "Join", no link, no reply sent by Daymux. It also brings the need to choose which of the device's accounts Daymux reads, because Google accounts set up on the device come back through it.
4. **iCloud on Windows PC cannot be promised with the rest.** It rests on a service Apple does not document and on a password that also opens mail and contacts. This contradicts "every account connects on all three devices".
5. **Replying is its own stage and concerns Google only.** It needs write access asked at connection, or a new authorization on each computer. For iCloud the benefit is absent, except through the system screen on iPhone if that counts.
6. **Recognising one event across accounts arrives with the second Google account.** It is also needed as soon as the device's calendar store is read.
7. **Showing a cancellation depends on the local archive.** At both services Daymux learns of it by comparing with its own copy.
8. **What a read stage needs is read access only.** Free marker, series, calendars and links add no prerequisite.

Four rules cannot be applied as decided. They are gathered in [Where Google Calendar or iCloud cannot do what was decided for events, what does Daymux do instead?](https://github.com/creolabshq/daymux/issues/33), which blocks the ordering of stages.

## What only a hands-on check can settle

Public documentation leaves these open. None can be checked without an account.

- Whether iCloud accepts a third-party connection with an app-specific password, and what it then exposes: shared calendars, replies, sync reports.
- Whether a cancelled invitation stays on an iCloud calendar with a cancelled status.
- Whether the identifier from Apple's calendar store equals the one Google exposes for the same event.
- Whether Google keeps one identifier across a "this and following events" edit, and what Apple's store does.
- Whether a reply to one occurrence at Google behaves as inferred.
- Which class Google gives each narrow scope. It is shown only in the developer console.
- Whether a Mac app distributed through the App Store may send the scripting command that reveals an event in Calendar.

Each part ends with its full list of open points.

---

## Part A. Google Calendar: full findings

Original title: Google Calendar API: what an independent third-party app can do with a calendar event.

Access date: **2026-12-18**. Every page cited below was fetched that day as a public page, without signing in and without calling any API.

Scope of the question: a personal daily dashboard on Mac, Windows PC and iPhone that brings together several Google accounts for one person. Read access is enough for an account to count. Write access is an optional extra.

### How to read this document

- **Documented**: Google states it on the cited page. The quote is verbatim. Only whitespace is normalised, and the items of a bulleted list or the rows of a table are written on one line, separated by commas.
- Straight double quotes are reserved for text copied from a source. Every quoted passage was checked by script against the saved copy of its page.
- **Inferred**: follows from documented fields or statements, but Google does not say it outright.
- **Unverified**: no primary source confirms it. Treat as a lead only.
- Sources are limited to developers.google.com, support.google.com, knowledge.workspace.google.com, workspace.google.com (terms) and RFC 5545.
- No cited page failed to fetch. Four guessed URLs returned 404 and are not cited. The Google Cloud console, which is where Google shows the sensitivity class of each scope, needs a sign-in and was not opened.

### Summary

| # | Capability | Available? | Access needed (narrowest documented scope) | Main limit | Fallback |
|---|---|---|---|---|---|
| 1 | Reply to an invitation (yes / no / maybe, one occurrence or the series, change it later) | Yes. `attendees[].responseStatus`, plus a note in `attendees[].comment`, through `events.patch` or `events.update` | Write. `calendar.events.owned` for calendars the account owns, `calendar.events` when the copy sits on a shared calendar | No API field for "propose a new time" or for in-room versus virtual attendance. On a calendar shared with me the reply belongs to that calendar's owner, not to me. Notification default is `externalOnly` | Show the current reply read-only and open `htmlLink` so the person replies in Google Calendar |
| 2 | Tell my calendars from shared or subscribed ones | Partly. `primary`, `accessRole`, `dataOwner` on the calendar list | Read. `calendar.calendarlist.readonly` | No documented field separates a calendar subscribed by URL, a holiday calendar and a calendar another person shared | Three safe classes (primary, owned secondary, other by access level) and let the person relabel the rest |
| 3 | Video-call link designated by the calendar | Yes for Google Meet and for providers integrated as add-ons. `conferenceData.entryPoints[]`, `hangoutLink` | Read. `calendar.events.readonly` (or `calendar.events.owned.readonly`) | A link typed into `location` or `description` is plain text, not a structured field | Scan `location` and `description` for a URL, shown as a guess |
| 4 | Marker saying the event leaves me free | Yes. `transparency` (`opaque` default, `transparent`) | Read | Per-copy value. Working location is always `transparent`, focus time and out of office always `opaque`. A declined invitation is told apart by my own attendee entry, not by `transparency` | `freebusy.query` for calendars that only expose busy blocks |
| 5 | Cancelled event kept and marked, or removed | Kept for a while as `status: "cancelled"`, hidden from list results unless asked for | Read | Cancelled entries "eventually disappear", no duration given. No field says who cancelled | Keep a local copy, treat a cancelled entry as removed |
| 6 | Several events form one series | Yes. `recurrence` on the parent, `recurringEventId` and `originalStartTime` on occurrences, `events.instances`, `singleEvents` | Read | What happens to the link after "this and following events" is not in the current guide | Group by `recurringEventId`, then by `iCalUID` |
| 7 | Link that opens the event in the calendar | Yes. `htmlLink`, documented as a link to the web UI | Read | No documented behaviour for the Google Calendar app on iPhone, nor for Mac or Windows | Open the link in the default browser |
| 8 | Same event received through two accounts | Yes. `iCalUID`, searchable with `events.list?iCalUID=` | Read | All occurrences of a recurring event share it, so it does not identify one occurrence. The search parameter cannot be combined with a sync token | Match on `iCalUID` plus `originalStartTime`, then fall back to start, end, title and organizer |

### 1. Replying to an invitation

#### How the API expresses it

- **Documented.** The reply is a writable field on the attendee entry. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `attendees[].responseStatus`: "The attendee's response status. Possible values are: "needsAction" - The attendee has not responded to the invitation (recommended for new events). "declined" - The attendee has declined the invitation. "tentative" - The attendee has tentatively accepted the invitation. "accepted" - The attendee has accepted the invitation."
- **Documented.** My own entry is flagged. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `attendees[].self`: "Whether this entry represents the calendar on which this copy of the event appears. Read-only. The default is False."
- **Documented.** The reply is the one change an attendee can send back to the organizer. [Invite users to an event](https://developers.google.com/workspace/calendar/api/concepts/inviting-attendees-to-events): "The only event change that is propagated from attendees back to the organizer is the attendee's response status, stored in the attendees[].responseStatus property."
- **Documented.** A note can travel with the reply. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `attendees[].comment` (marked writable): "The attendee's response comment. Optional." The same entry also carries `attendees[].additionalGuests`: "Number of additional guests. Optional. The default is 0."
- **Documented.** The method is `events.patch` or `events.update`. There is no dedicated reply method in the REST reference. [Events: patch](https://developers.google.com/workspace/calendar/api/v3/reference/events/patch): "Updates an event. This method supports patch semantics. Note that each patch request consumes three quota units; prefer using a get followed by an update. The field values you specify replace the existing values. Fields that you don't specify in the request remain unchanged. Array fields, if specified, overwrite the existing arrays; this discards any previous array elements."
- **Documented.** A flag exists to send only one's own reply. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `attendeesOmitted`: "Whether attendees may have been omitted from the event's representation. When retrieving an event, this may be due to a restriction specified by the maxAttendee query parameter. When updating an event, this can be used to only update the participant's response. Optional. The default is False."
- **Inferred.** The practical recipe is a patch on the account's copy with `attendeesOmitted: true` and a single attendee entry (the one with `self`). Google gives no worked example of this request, only the two field descriptions above.

#### Access needed

- **Documented.** Write scope is required. [Events: patch](https://developers.google.com/workspace/calendar/api/v3/reference/events/patch): "This request requires authorization with at least one of the following scopes:" followed by a table with four rows: `calendar`, `calendar.events`, `calendar.app.created`, `calendar.events.owned`. `events.update` lists the same four.
- **Documented.** Meaning of the two candidate scopes. [Choose Google Calendar API scopes](https://developers.google.com/workspace/calendar/api/auth): `calendar.events.owned` is "See, create, change, and delete events on Google calendars you own." and `calendar.events` is "View and edit events on all your calendars."
- **Inferred.** `calendar.events.owned` is the narrowest scope that lets an account answer invitations on its own primary calendar. The support for this is [Calendars and events](https://developers.google.com/workspace/calendar/api/concepts/events-calendars): "Primary calendars are owned by their associated user account; other calendars are owned by a single data owner." Google does not define "calendars you own" for this scope (data owner, or anyone with the `owner` role). See Open points.

#### One occurrence versus the whole series

- **Documented.** An occurrence is an event with its own id, and changing it creates an exception. [Recurring events](https://developers.google.com/workspace/calendar/api/guides/recurringevents): "To modify a single instance (creating an exception), client applications must first retrieve the instance and then update it by sending an authorized PUT request to the instance edit URL with updated data in the body."
- **Documented.** Exceptions may carry attendee differences. [Calendars and events](https://developers.google.com/workspace/calendar/api/concepts/events-calendars): "Instances that differ from their parent recurring event are called exceptions. For example, an exception may have a different summary, a different start time, or additional attendees invited only to that instance."
- **Inferred.** Replying to one occurrence means writing `responseStatus` on that instance's id. Replying to the series means writing it on the parent recurring event. Google gives no reply-specific example for either.
- **Unverified.** A reply for "this and following events". Nothing in the API documentation describes it.

#### Changing the reply later

- **Inferred.** `responseStatus` is a plain writable field with no documented one-shot restriction, so a later patch replaces the earlier reply. The consumer help confirms that replies can be changed: [Respond to event invitations](https://support.google.com/calendar/answer/37135?hl=en) lists "Modify your RSVP." among what a forwarded recipient can do.

#### A guest who cannot otherwise edit the event

- **Documented.** Guests cannot edit by default. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `guestsCanModify`: "Whether attendees other than the organizer can modify the event. Optional. The default is False."
- **Documented.** What a guest changes otherwise stays local. [Invite users to an event](https://developers.google.com/workspace/calendar/api/concepts/inviting-attendees-to-events): "Attendees can also change the shared properties of the event. However, these changes are only reflected on their own copy and might be lost if the organizer makes a change."
- **Documented.** A full `update` from a guest can fail on shared properties, and Google points to `patch`. [Handle API errors](https://developers.google.com/workspace/calendar/api/guides/errors), "403: Forbidden for non-organizer": "The event update request is attempting to set one of the shared event properties in a copy that isn't the organizer's. Shared properties (for example, guestsCanInviteOthers, guestsCanModify, or guestsCanSeeOtherGuests) can only be set by the organizer." Suggested action: "Consider using Events: patch instead."
- **Inferred.** A guest can therefore change their own reply without edit rights on the event. What is needed is write access to the calendar that holds the guest's copy, not `guestsCanModify`. Google states the propagation rule and the error, but never says outright that a guest can always reply.
- **Documented.** A locked copy restricts other fields, not the reply. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `locked`: "Whether this is a locked event copy where no changes can be made to the main event fields "summary", "description", "location", "start", "end" or "recurrence". The default is False. Read-Only."

#### Events on a calendar shared with me

- **Documented.** Setting a reply on someone else's calendar needs write access to that calendar, and it sets that calendar's reply. [Invite users to an event](https://developers.google.com/workspace/calendar/api/concepts/inviting-attendees-to-events): "Use the Events: update method to set the attendee's RSVP to accepted or tentative. You must have write access to the attendee's calendar."
- **Documented.** `self` follows the calendar, not the signed-in person (quoted at the top of this section). On a calendar shared with me, the entry flagged `self` is the calendar owner's.
- **Inferred.** With `reader` or `freeBusyReader` access no reply is possible. With `writer` access the app would be answering on behalf of the calendar's owner. If I am invited myself, my reply lives on the copy in my own primary calendar.
- **Documented.** Access levels come back with the calendar. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list), response field `accessRole`: ""reader" - The user has read access to the calendar. Private events will appear to users with reader access, but event details will be hidden."

#### Events created automatically from email

- **Documented.** They are a distinct type. [Event types](https://developers.google.com/workspace/calendar/api/guides/event-types): "Events automatically generated from Gmail have the 'fromGmail' event type."
- **Documented.** A short list of fields can be written. Same page: "The API allows updating the colorId, reminders, visibility, transparency, status, attendees, private and shared extended properties using the update and patch methods."
- **Documented.** The recipient is recorded as organizer. [Google Calendar API release notes](https://developers.google.com/workspace/calendar/release-notes), May 22, 2024: "Events from Gmail use the email address of the email recipient as the event organizer instead of unknownorganizer@calendar.google.com."
- **Documented.** They are not invitations. [Invite people to your Google Calendar event](https://support.google.com/calendar/answer/37161?hl=en): "You can't invite people to events: Automatically created from Gmail." And [Manage your events from Gmail](https://support.google.com/calendar/answer/6084018?hl=en): "Your changes show up only on your calendar."
- **Inferred.** There is nobody to answer. The app should not offer a reply on an event whose `eventType` is `fromGmail`.

#### Invitations that are not on the calendar yet

- **Documented.** Depending on the person's setting, an invitation may not exist as an event until they answer by email. [Invite users to an event](https://developers.google.com/workspace/calendar/api/concepts/inviting-attendees-to-events): "If users have the setting When I respond in email, all invitations aren't added to their calendar until the user RSVPs by clicking Yes, Maybe, or No in the invitation email."
- **Documented.** A list parameter exists for hidden invitations. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list), `showHiddenInvitations`: "Whether to include hidden invitations in the result. Optional. The default is False."
- **Unverified.** Whether `showHiddenInvitations` returns the invitations withheld by the "When I respond in email" or "Only if the sender is known" settings.

#### Notifications to the organizer

- **Documented.** The write call controls guest emails with `sendUpdates`. [Events: patch](https://developers.google.com/workspace/calendar/api/v3/reference/events/patch): "Guests who should receive notifications about the event update (for example, title changes, etc.). The default is externalOnly. Acceptable values are: "all": Notifications are sent to all guests. "externalOnly": Notifications are sent to non-Google Calendar guests only. "none": No notifications are sent."
- **Documented.** The older flag is deprecated and never fully silenced email. Same page, `sendNotifications`: "Deprecated. Please use sendUpdates instead. Whether to send notifications about the event update (for example, description changes, etc.). Note that some emails might still be sent even if you set the value to false. The default is false."
- **Documented.** In the product, the organizer is told. [Respond to event invitations](https://support.google.com/calendar/answer/37135?hl=en): "When you respond to an invitation, the organizer gets a notification." The organizer can turn the email off: [Invite people to your Google Calendar event](https://support.google.com/calendar/answer/37161?hl=en): "After a guest responds to your event, you receive an email notification and your event updates with their RSVP status. You can also opt out of email notifications for RSVPs."
- **Documented.** That organizer preference is visible per calendar. [CalendarList](https://developers.google.com/workspace/calendar/api/v3/reference/calendarList), `notificationSettings.notifications[].type`: ""eventResponse" - Notification sent when an attendee responds to the event invitation."
- **Unverified.** Whether `sendUpdates=none` on a guest's reply suppresses the organizer's email. The parameter text speaks of "guests", and the organizer's own notification settings also apply.
- **Documented.** Large events stop propagating replies to other guests. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `attendees[].responseStatus`: "Furthermore, if more than 200 guests are invited to the event, response status is not propagated to the guests."

#### What the Google Calendar UI offers that the REST API does not

- **Documented (UI).** Proposing a new time. [Respond to event invitations](https://support.google.com/calendar/answer/37135?hl=en): "If you can’t attend an event or need to inform the event organizer about schedule conflicts, you can propose a new time." with the limits "You can’t propose a new time for: Events with more than 200 guests, All day events".
- **Inferred.** The Events resource has no field or method for a time proposal. The full resource representation was read on [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events) and nothing there carries a proposed time.
- **Documented (UI).** In-room or virtual attendance, for Google Workspace accounts. [Respond to event invitations, Google Workspace Learning Center](https://support.google.com/a/users/answer/9283119?hl=en): "If you set your working location, your RSVP defaults to: Yes, in a meeting room, when you join from an office. Yes, joining virtually, when you join from another location."
- **Inferred.** The Events resource has no field for the join method. The attendee entry lists only `id`, `email`, `displayName`, `organizer`, `self`, `resource`, `optional`, `responseStatus`, `comment`, `additionalGuests`, `asyncOperation`.
- **Documented (UI) and available in the API.** A note with the reply. [Respond to event invitations](https://support.google.com/calendar/answer/37135?hl=en), under the heading "Add a note with your response": "Important: Your note is visible to all invitees." The API counterpart is `attendees[].comment` (quoted above). That the UI note and the API comment are the same value is **Inferred**.
- **Documented.** A reply tool exists on Google's separate Calendar MCP server, which is aimed at AI agents and is not the REST API. [MCP Reference: calendarmcp.googleapis.com](https://developers.google.com/workspace/calendar/api/v3/reference/mcp) lists the tools "create_event, delete_event, get_event, list_calendars, list_events, respond_to_event, search_events, suggest_time, update_event".

#### Fallback

- With read access only: show `responseStatus` of the `self` entry and offer `htmlLink` (section 7) so the person replies in Google Calendar.
- With write access but on a `fromGmail` event, or on a calendar where `accessRole` is below `writer`: no reply control.

### 2. Telling my own calendars from those shared with me or subscribed

#### Fields that exist

- **Documented.** The primary calendar is flagged. [CalendarList](https://developers.google.com/workspace/calendar/api/v3/reference/calendarList), `primary`: "Whether the calendar is the primary calendar of the authenticated user. Read-only. Optional. The default is False."
- **Documented.** The access level on each calendar. Same page, `accessRole`: "The effective access role that the authenticated user has on the calendar. Read-only. Possible values are: "freeBusyReader" - Provides read access to free/busy information. "reader" - Provides read access to the calendar. Private events will appear to users with reader access, but event details will be hidden. "writerWithoutPrivateAccess" - Provides read and write access to the calendar. Private events will appear to users with writerWithoutPrivateAccess access, but event details will be hidden. "writer" - Provides read and write access to the calendar. Private events will appear to users with writer access, and event details will be visible. "owner" - Provides manager access to the calendar. This role has all of the permissions of the writer role with the additional ability to see and modify access levels of other users."
- **Documented.** `owner` does not mean "mine". Same page: "Important: the owner role is different from the calendar's data owner. A calendar has a single data owner, but can have multiple users with owner role."
- **Documented.** The real owner of a secondary calendar is exposed. Same page, `dataOwner`: "The email of the owner of the calendar. Set only for secondary calendars. Read-only." Introduced in [Google Calendar API release notes](https://developers.google.com/workspace/calendar/release-notes), October 27, 2025: "Secondary calendars will now have a single data owner. This applies to both existing and newly created calendars. In the Calendar API, the data owner's email address will be in the read-only dataOwner field in the Calendars and CalendarList resources."
- **Documented.** Display state. Same page: `hidden` "Whether the calendar has been hidden from the list. Optional. The attribute is only returned when the calendar is hidden, in which case the value is true." and `selected` "Whether the calendar content shows up in the calendar UI. Optional. The default is False."
- **Documented.** Listing options. [CalendarList: list](https://developers.google.com/workspace/calendar/api/v3/reference/calendarList/list): `minAccessRole` "The minimum access role for the user in the returned entries. Optional. The default is no restriction.", `showHidden` "Whether to show hidden entries. Optional. The default is False.", and `showOwnOrganizationOnly` "Whether to show only entries for calendars from the organization. This parameter is only applicable to Google Workspace users. Optional. The default is False."
- **Documented.** A calendar shared with the account is not necessarily in its list. [Calendar sharing](https://developers.google.com/workspace/calendar/api/concepts/sharing): "Note: Sharing a calendar with a user no longer automatically inserts the calendar into their CalendarList. If you want the user to see and interact with the shared calendar, call the CalendarList: insert() method."

#### Mapping the five kinds asked about

| Kind | How to recognise it | Label |
|---|---|---|
| My primary calendar | `primary: true` | Documented |
| Secondary calendar I own | `dataOwner` equals the account's address | Inferred from the `dataOwner` description. `accessRole: "owner"` alone is not enough, per the "Important" note |
| Calendar another person shared with me | `accessRole` gives the level. For a secondary calendar, `dataOwner` is someone else. For another person's primary calendar, `dataOwner` is absent ("Set only for secondary calendars") and the calendar id is that person's address | Access level is Documented. The recognition rule is Inferred. The id rule rests on [Calendars and events](https://developers.google.com/workspace/calendar/api/concepts/events-calendars): "its ID usually matches the user's primary email address" |
| Calendar subscribed by URL | No field | No documented field makes this distinction |
| Built-in calendars (holidays, birthdays) | No field | No documented field makes this distinction |

- **Plainly: no documented field** on the CalendarList or Calendars resource says that a calendar was added from a URL, that it is a holiday calendar, or that Google provides it. The resource has no type or source property.
- **Unverified.** Recognising these by the shape of the calendar id. The only Google page found that shows such an id uses it as an example, not as a contract. [Class CalendarApp](https://developers.google.com/apps-script/reference/calendar/calendar-app) has a code sample commented "// Gets the public calendar "US Holidays" by ID." that passes the id `en.usa#holiday@group.v.calendar.google.com`. No primary page documents a suffix for calendars added from a URL.
- **Documented (UI).** How a URL subscription is made. [Subscribe to someone else’s calendar](https://support.google.com/calendar/answer/37100?hl=en): "On the left, next to "Other calendars," click Add other calendars From URL. Enter the URL of the published calendar."
- **Documented.** Birthdays are events of a special type, not only a calendar. [Event types](https://developers.google.com/workspace/calendar/api/guides/event-types): "Birthdays are special all-day events with an annual recurrence." and "Google Calendar API supports get, instances, and list methods for reading birthday events."
- **Unverified.** Whether a "Birthdays" entry appears in `calendarList.list`, and on which calendar birthday events are returned. The UI shows a Birthdays entry under My calendars ([Manage birthdays on your calendar](https://support.google.com/calendar/answer/13748346?hl=en): "This hides both manually created birthdays and those imported from Google Contacts." with the steps "To expand it, click My calendars." and "Uncheck the box."), but the API pages do not say how that maps to the calendar list.

#### Access needed

- **Documented.** [CalendarList: list](https://developers.google.com/workspace/calendar/api/v3/reference/calendarList/list): "This request requires authorization with at least one of the following scopes:" followed by a table with four rows: `calendar.readonly`, `calendar`, `calendar.calendarlist`, `calendar.calendarlist.readonly`. The narrowest is `calendar.calendarlist.readonly`: "See the list of Google calendars you're subscribed to."

#### Fallback

- Three classes are safe: primary (`primary`), owned secondary (`dataOwner` matches), and the remainder grouped by `accessRole`. Let the person relabel the remainder.
- The event type filter gives a second handle on built-in content: `eventTypes=birthday` on [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list).

### 3. A video-call link designated by the calendar itself

#### Structured fields

- **Documented.** The structured container. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `conferenceData`: "The conference-related information, such as details of a Google Meet conference."
- **Documented.** The join link is the video entry point. Same page, `conferenceData.entryPoints[].entryPointType`: ""video" - joining a conference over HTTP. A conference can have zero or one video entry point." and `conferenceData.entryPoints[].uri`: "The URI of the entry point. The maximum length is 1300 characters. Format: for video, http: or https: schema is required."
- **Documented.** Phone, SIP and "more" entry points, and access codes, sit in the same list (`entryPointType` values "phone", "sip", "more", and the fields `pin`, `accessCode`, `meetingCode`, `passcode`, `password`).
- **Documented.** The provider is named. Same page, `conferenceData.conferenceSolution.name`: "The user-visible name of this solution. Not localized." with `iconUri`: "The user-visible icon for this solution."
- **Documented.** A legacy shortcut exists. Same page, `hangoutLink`: "An absolute link to the Google Hangout associated with this event. Read-only."
- **Unverified.** That `hangoutLink` is filled for every Google Meet event. The description only mentions "Google Hangout". Prefer `conferenceData`.

#### Third-party conferencing

- **Documented.** Third-party providers appear in the same structure under a dedicated type. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `conferenceData.conferenceSolution.key.type`: "The possible values are: "eventHangout" for Hangouts for consumers (deprecated; existing events may show this conference solution type but new conferences cannot be created) "eventNamedHangout" for classic Hangouts for Google Workspace users (deprecated; existing events may show this conference solution type but new conferences cannot be created) "hangoutsMeet" for Google Meet (http://meet.google.com) "addOn" for 3P conference providers"
- **Documented.** Google requires that split. [Google Calendar API release notes](https://developers.google.com/workspace/calendar/release-notes), January 11, 2021: "only Google Meet calls can have conferenceData.conferenceSolution.key.type set to hangoutsMeet. All 3P video conference providers are expected to set conferenceData.conferenceSolution.key.type to addOn."
- **Documented.** A client must cope with unknown types. Same field: "If a client encounters an unfamiliar or empty type, it should still be able to display the entry points. However, it should disallow modifications."
- **Documented.** This only covers providers integrated through an add-on. Otherwise the link is pasted by hand. [Third-party conferencing overview](https://developers.google.com/workspace/add-ons/calendar/conferencing/overview): "However, if a user wants to use a third-party conference (such as WebEx) instead of Meet, the process is more complex. Typically this requires the user to create the conference outside of Calendar and then copy a conference code into the Calendar event description."

#### Links buried in location or description

- **Documented.** Both are free text. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `location`: "Geographic location of the event as free-form text. Optional." and `description`: "Description of the event. Can contain HTML. Optional."
- **Inferred.** A link in either field is not designated by the calendar. Finding it is the app's own heuristic, and `description` may hold HTML.

#### Access needed

- **Documented.** Any event read scope. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list): "This request allows authorization with at least one of the following scopes:" followed by a table with nine rows: `calendar.readonly`, `calendar`, `calendar.events.readonly`, `calendar.events`, `calendar.app.created`, `calendar.events.freebusy`, `calendar.events.owned`, `calendar.events.owned.readonly`, `calendar.events.public.readonly`.
- **Inferred.** Reading needs no version parameter. `conferenceDataVersion` is listed only on the write methods ([Events: patch](https://developers.google.com/workspace/calendar/api/v3/reference/events/patch): "Version 0 assumes no conference data support and ignores conference data in the event's body."), not on `events.list` or `events.get`.
- **Documented.** Details can be hidden on shared calendars. With `reader` access, "Private events will appear to users with reader access, but event details will be hidden." With free/busy access there are no details at all (section 4).
- **Documented, relevant only if the app ever writes events.** [Create events](https://developers.google.com/workspace/calendar/api/guides/create-events): "Important: You must perform a full sync of all events before enabling the conference data support (by setting of the conferenceDataVersion request parameter to 1 for event modifications) when adding conference support into your existing app that stores events locally. If you do not perform a sync first, you may inadvertently remove existing conferences from users' events."

#### Fallback

- Order of preference: `conferenceData.entryPoints` with `entryPointType: "video"`, then `hangoutLink`, then a URL found in `location` or `description`, presented as a guess.

### 4. The marker saying an event leaves me free

#### The field

- **Documented.** [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `transparency`: "Whether the event blocks time on the calendar. Optional. Possible values are: "opaque" - Default value. The event does block time on the calendar. This is equivalent to setting Show me as to Busy in the Calendar UI. "transparent" - The event does not block time on the calendar. This is equivalent to setting Show me as to Available in the Calendar UI."
- **Inferred.** The field is optional and `opaque` is the default, so an event without `transparency` blocks time.
- **Documented.** The value belongs to each copy, not to the meeting. [Invite users to an event](https://developers.google.com/workspace/calendar/api/concepts/inviting-attendees-to-events): "Not all information is shared between all the event copies. Some properties are private, such as reminders, colorId, transparency, or the extendedProperties.private property. These properties are controlled by the attendee's settings and not by the organizer calendar."
- **Inferred.** The same meeting can be busy in one account and free in another. Read the marker on the copy of the account being displayed.

#### Related event types

- **Documented.** [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `eventType`: "Specific type of the event. This cannot be modified after the event is created. Possible values are: "birthday" - A special all-day event with an annual recurrence. "default" - A regular event or not further specified. "focusTime" - A focus-time event. "fromGmail" - An event from Gmail. This type of event cannot be created. "outOfOffice" - An out-of-office event. "workingLocation" - A working location event."
- **Documented.** Working location never blocks time. [Manage focus time, out of office, and working location events](https://developers.google.com/workspace/calendar/api/guides/calendar-status), "Create working location": "Set the visibility field to 'public'. Set the transparency field to 'transparent'."
- **Documented.** Focus time and out of office always block time. Same page: for focus time "Set the transparency field to 'opaque'." and "Focus times cannot be all-day events." For out of office "Set the transparency field to 'opaque'." and "Out of office events cannot be all-day events."
- **Documented.** Birthdays never block time. [Event types](https://developers.google.com/workspace/calendar/api/guides/event-types): "transparency field value must be 'transparent'."
- **Documented.** These are statuses, not meetings. [Manage focus time, out of office, and working location events](https://developers.google.com/workspace/calendar/api/guides/calendar-status): "Status events describe where users are or what they're doing, including whether they're in focus time, out of office, or working from a certain location." and "These features are only available on primary calendars, and to some Google Calendar users."
- **Documented.** Out of office and focus time can decline invitations automatically. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `outOfOfficeProperties.autoDeclineMode`: "Whether to decline meeting invitations which overlap Out of office events. Valid values are declineNone, meaning that no meeting invitations are declined; declineAllConflictingInvitations, meaning that all conflicting meeting invitations that conflict with the event are declined; and declineOnlyNewConflictingInvitations, meaning that only new conflicting meeting invitations which arrive while the Out of office event is present are to be declined."
- **Documented.** Overlapping working locations have a display rule. Same guide: "Timed events take precedence over all-day events. Single events take precedence over recurring events and their exceptions. Events which start later take precedence over events which start earlier."
- **Documented.** They can be filtered in or out. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list), `eventTypes`: "Event types to return. Optional. This parameter can be repeated multiple times to return events of different types. If unset, returns all event types."
- **Inferred reading for a daily view.** Working location: a label for the day, never a busy block. Out of office: a busy block, and a likely explanation for declined invitations. Focus time: a busy block the person set for themselves. Birthday: an all-day note.

#### Is a declined invitation distinguishable?

- **Documented fields, inferred rule.** Yes: the attendee entry with `self: true` has `responseStatus: "declined"`. `transparency` does not change when an invitation is declined.
- **Documented.** Whether Google's own UI shows declined events is a user setting. [Settings](https://developers.google.com/workspace/calendar/api/v3/reference/settings), `showDeclinedEvents`: "Whether events to which the user responded “No” should be shown on the user’s calendar." Default value “true”.
- **Unverified.** Whether that setting changes what `events.list` returns. Nothing on the list page says declined events are filtered. Also unverified: whether a declined event counts as busy in `freebusy.query`.
- **Documented.** Do not confuse the event's own `status` with a reply. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `status`: ""tentative" - The event is tentatively confirmed." That is the event, while `attendees[].responseStatus: "tentative"` is one person's "maybe".

#### When details are not visible

- **Documented.** [Calendar sharing](https://developers.google.com/workspace/calendar/api/concepts/sharing), role `freeBusyReader`: "Lets the grantee see whether the calendar is free or busy at a given time, but does not allow access to event details. Free/busy information can be retrieved using the freeBusy.query operation."
- **Documented.** [Freebusy: query](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query): "Returns free/busy information for a set of calendars." Its scope table has four rows: `calendar.readonly`, `calendar`, `calendar.events.freebusy`, `calendar.freebusy`. Limit: `calendarExpansionMax` "Maximal number of calendars for which FreeBusy information is to be provided. Optional. Maximum value is 50."

#### Fallback

- Missing `transparency` means busy. For a free/busy-only calendar, show the busy blocks from `freebusy.query` without titles.

### 5. Is a cancelled event kept and marked, or simply removed?

#### Status values

- **Documented.** [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `status`: "Status of the event. Optional. Possible values are: "confirmed" - The event is confirmed. This is the default status. "tentative" - The event is tentatively confirmed. "cancelled" - The event is cancelled (deleted). The list method returns cancelled events only on incremental sync (when syncToken or updatedMin are specified) or if the showDeleted flag is set to true. The get method always returns them."

#### What list requests return

- **Documented.** By default cancelled events are left out. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list), `showDeleted`: "Whether to include deleted events (with status equals "cancelled") in the result. Cancelled instances of recurring events (but not the underlying recurring event) will still be included if showDeleted and singleEvents are both False. If showDeleted and singleEvents are both True, only single instances of deleted events (but not the underlying recurring events) are returned. Optional. The default is False."
- **Documented.** `events.get` always returns them (quote above). A request to delete an already-deleted event fails cleanly: [Handle API errors](https://developers.google.com/workspace/calendar/api/guides/errors), "410: Gone": "This error can also occur if a request attempts to delete an event that has already been deleted."

#### Under incremental sync

- **Documented.** Deletions always come through. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list), `syncToken`: "It makes the result of this list request contain only entries that have changed since then. All events deleted since the previous list request will always be in the result set and it is not allowed to set showDeleted to False."
- **Documented.** Same idea in the guide. [Synchronize resources efficiently](https://developers.google.com/workspace/calendar/api/guides/sync): "Keep in mind that the result will always contain deleted entries, so that the clients get the chance to remove them from storage."
- **Documented.** `updatedMin` behaves alike. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list): "When specified, entries deleted since this time will always be included regardless of showDeleted."

#### Two meanings of "cancelled"

- **Documented.** [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `status`: "A cancelled status represents two different states depending on the event type: Cancelled exceptions of an uncancelled recurring event indicate that this instance should no longer be presented to the user. Clients should store these events for the lifetime of the parent recurring event. Cancelled exceptions are only guaranteed to have values for the id, recurringEventId and originalStartTime fields populated. The other fields might be empty. All other cancelled events represent deleted events. Clients should remove their locally synced copies. Such cancelled events will eventually disappear, so do not rely on them being available indefinitely. Deleted events are only guaranteed to have the id field populated."
- **Documented.** A removed occurrence of a series is therefore a small stub the app must keep. It is also how a single occurrence is cancelled through the API. [Recurring events](https://developers.google.com/workspace/calendar/api/guides/recurringevents): "The following example shows how to cancel an instance of a recurring event." with `"status": "cancelled"` on the instance.
- **Documented.** A series can also exclude dates in its rule instead. [Calendars and events](https://developers.google.com/workspace/calendar/api/concepts/events-calendars): "The EXDATE property is similar to RDATE, but specifies dates or date-times when the event should not happen."

#### How long cancelled entries stay

- **Documented.** No duration in the API documentation: "Such cancelled events will eventually disappear, so do not rely on them being available indefinitely."
- **Documented (UI).** The product keeps deleted events in a trash for 30 days. [Delete an event](https://support.google.com/calendar/answer/37113?hl=en): "When you delete an event or mark it as spam, it stays in that calendar's trash for 30 days."
- **Unverified.** That the API's cancelled entries follow the same 30 days. No page ties the two together.
- **Documented.** Some deletions skip the trash. Same help page: "Important: If you choose This and following events or All following, the deleted events are not moved to the trash and can't be restored."
- **Documented.** Sync tokens also expire, with no stated lifetime. [Synchronize resources efficiently](https://developers.google.com/workspace/calendar/api/guides/sync): "Sometimes sync tokens are invalidated by the server, for various reasons including token expiration or changes in related ACLs. In such cases, the server will respond to an incremental request with a response code 410. This should trigger a full wipe of the client’s store and a new full sync."

#### Cancelled by the organizer versus removed by me

- **Documented.** Both leave `status: "cancelled"`, and both may keep their details. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `status`: "On the organizer's calendar, cancelled events continue to expose event details (summary, location, etc.) so that they can be restored (undeleted). Similarly, the events to which the user was invited and that they manually removed continue to provide details. However, incremental sync requests with showDeleted set to false will not return these details."
- **No documented field tells the two apart.** No property names who cancelled.
- **Inferred, weak.** Invitations I removed "continue to provide details", while other deleted events "are only guaranteed to have the id field populated". Presence of details is therefore a hint, not a rule.
- **Documented (UI).** Removing an invitation is reported to the organizer as a decline. [Delete an event](https://support.google.com/calendar/answer/37113?hl=en): "After you remove an event, Calendar tells the event organizer you declined the event." And deleting an event one does not own is local: "If you delete an event you don't own, it is only removed from your calendar."
- **Documented.** A third case produces a bare cancelled entry. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events): "If an event changes its organizer (for example via the move operation) and the original organizer is not on the attendee list, it will leave behind a cancelled event where only the id field is guaranteed to be populated."
- **Practical note.** To keep details of cancelled entries during incremental sync, pass `showDeleted=true` explicitly (last sentence of the first quote in this subsection).

#### Fallback

- Keep the app's own last-known copy of each event. When a cancelled entry arrives, mark the local copy as cancelled rather than relying on the service to return details.

### 6. Does the service state that several events form one series?

#### On the parent

- **Documented.** [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `recurrence[]`: "List of RRULE, EXRULE, RDATE and EXDATE lines for a recurring event, as specified in RFC5545. Note that DTSTART and DTEND lines are not allowed in this field; event start and end times are specified in the start and end fields. This field is omitted for single events or instances of recurring events."
- **Documented.** The parent's times describe the first occurrence. Same page, `start`: "The (inclusive) start time of the event. For a recurring event, this is the start time of the first instance."

#### On occurrences

- **Documented.** Same page, `recurringEventId`: "For an instance of a recurring event, this is the id of the recurring event to which this instance belongs. Immutable."
- **Documented.** Same page, `originalStartTime`: "For an instance of a recurring event, this is the time at which this event would start according to the recurrence data in the recurring event identified by recurringEventId. It uniquely identifies the instance within the recurring event series even if the instance was moved to a different time. Immutable."
- **Documented.** [Recurring events](https://developers.google.com/workspace/calendar/api/guides/recurringevents): "Individual instances are similar to single events. Unlike their parent recurring events, instances do not have the recurrence field set."

#### Getting the occurrences

- **Documented.** [Events: instances](https://developers.google.com/workspace/calendar/api/v3/reference/events/instances): "Returns instances of the specified recurring event." It takes `timeMin`, `timeMax`, `showDeleted` and `originalStart` ("The original start time of the instance in the result. Optional.").
- **Documented.** What a plain list returns. [Recurring events](https://developers.google.com/workspace/calendar/api/guides/recurringevents): "The events.list() request by default only returns single events, recurring events, and exceptions; instances that are not exceptions are not returned. If the singleEvents parameter is set true then all individual instances appear in the result, but underlying recurring events don't."
- **Documented.** The expand option. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list), `singleEvents`: "Whether to expand recurring events into instances and only return single one-off events and instances of recurring events, but not the underlying recurring events themselves. Optional. The default is False." Ordering by start time requires it: ""startTime": Order by the start date/time (ascending). This is only available when querying single events (i.e. the parameter singleEvents is True)"
- **Documented.** Free/busy readers always get the expanded form. [Recurring events](https://developers.google.com/workspace/calendar/api/guides/recurringevents): "When a user who has free/busy permissions queries events.list(), it behaves as if singleEvent is true."
- **Inferred.** With `singleEvents=true` the parent is not returned, so the recurrence rule itself is not in the result. An app that wants to say "every Tuesday" must fetch the parent with `events.get` on `recurringEventId`.

#### Modified occurrences (exceptions)

- **Documented.** [Calendars and events](https://developers.google.com/workspace/calendar/api/concepts/events-calendars): "Recurring event modifications can either affect the whole recurring event (and all of its instances), or only individual instances. Instances that differ from their parent recurring event are called exceptions." and "You can also cancel an instance altogether without removing the recurring event (instance cancellations are reflected in the event status)."
- **Documented.** An exception keeps pointing at its parent, since `recurringEventId` and `originalStartTime` are both "Immutable" and the second "uniquely identifies the instance within the recurring event series even if the instance was moved to a different time".

#### "This and following events"

- **Documented.** The current guide only warns about it. [Recurring events](https://developers.google.com/workspace/calendar/api/guides/recurringevents): "Warning: Do not modify instances individually when you want to modify the entire recurring event, or "this and following" instances. This creates lots of exceptions that clutter the calendar, slowing down access and sending a high number of change notifications to users."
- **Not documented.** As fetched, the guide has three sections (Create recurring events, Access instances, Modify or delete instances). It does not describe how a "this and following" change is represented, and no field links a series to a series it was split from.
- **Unverified.** That such a change ends the original series and starts a new recurring event with its own id, and whether the new one keeps the old `iCalUID`. An app cannot rely on a documented link between the two halves.

#### Access needed and fallback

- Any event read scope (list in section 3). `events.instances` accepts the same scopes as `events.list`.
- Fallback when the link is missing: group by `recurringEventId`, then by `iCalUID` (section 8).

### 7. A link that opens the event in the calendar

- **Documented.** [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `htmlLink`: "An absolute link to this event in the Google Calendar Web UI. Read-only."
- **Documented.** Its shape appears only in an example. [Recurring events](https://developers.google.com/workspace/calendar/api/guides/recurringevents): ""htmlLink": "https://www.google.com/calendar/event?eid=instanceEid"". Each occurrence has its own.
- **Not documented.** No Google developer or help page found describes this link opening the Google Calendar app on iPhone, or anything specific on Mac or Windows. The API reference says "Web UI" and nothing more. No documented URL scheme or app link for opening a given event in the Google Calendar app was found.
- **Unverified.** That the link opens the Google Calendar app on an iPhone where the app is installed. The only material found was user posts in Google's community forum, which are not Google statements.
- **Unverified.** Which signed-in Google account the web UI uses when the browser holds several sessions. The link carries no documented account selector, which matters for a dashboard mixing several accounts.
- **Documented, different purpose.** Two other links exist and should not be confused with `htmlLink`. A template link that creates a new event, starting `https://calendar.google.com/calendar/r/eventedit?action=TEMPLATE` ([Invite users to an event](https://developers.google.com/workspace/calendar/api/concepts/inviting-attendees-to-events): "you can provide a link with a pre-filled event for the user to add themselves."). And a share link made in the UI by the organizer: [Share events from your Google Calendar](https://support.google.com/calendar/answer/13839531?hl=en): "Guests can: Open the shared link in any browser".
- **Documented.** The mobile web UI exists as a destination. [Use Google Calendar in a mobile browser](https://support.google.com/calendar/answer/65923?hl=en): "You can use Google Calendar in your mobile browser."
- **Access needed.** Read. `htmlLink` is part of the event resource.
- **Fallback.** Open `htmlLink` in the system browser on all three platforms. Anything beyond that would have to be tested on real devices, since nothing is promised in writing.

### 8. Recognising the same event received through two accounts

#### The stable identifier

- **Documented.** [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `iCalUID`: "Event unique identifier as defined in RFC5545. It is used to uniquely identify events accross calendaring systems and must be supplied when importing events via the import method."
- **Documented.** What RFC 5545 means by it. [RFC 5545, section 3.8.4.7](https://www.rfc-editor.org/rfc/rfc5545.txt): "Purpose: This property defines the persistent, globally unique identifier for the calendar component." and "This property is an important method for group-scheduling applications to match requests with later replies, modifications, or deletion requests."
- **Documented.** Copies of one event are meant to share it. [Invite users to an event](https://developers.google.com/workspace/calendar/api/concepts/inviting-attendees-to-events): "Use the same event ID (iCalUID) for the organizer's and the attendee's copies and make sure to specify the organizer in the attendee's copy." and "Important: If you don't use the same event ID, future changes to the event made by the organizer won't be automatically propagated to the attendee."

#### How it differs from the event id

- **Documented.** [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `iCalUID`: "Note that the iCalUID and the id are not identical and only one of them should be supplied at event creation time. One difference in their semantics is that in recurring events, all occurrences of one event have different ids while they all share the same iCalUIDs."
- **Documented.** The id is opaque and scoped to one calendar. Same page, `id`: "Opaque identifier of the event." and "the ID must be unique per calendar".
- **Documented.** Google-to-Google invitations may even share the id. [Create events](https://developers.google.com/workspace/calendar/api/guides/create-events): "The event you create appears on all the primary calendars of the attendees you included with the same event ID." And [Invite users to an event](https://developers.google.com/workspace/calendar/api/concepts/inviting-attendees-to-events): "This calendar owns the shared event information, including ID, start and end time, summary, and description."
- **Inferred.** Do not key on `id` across accounts. It is only unique per calendar, and an event that came from another calendaring system has no reason to share it. `iCalUID` is the cross-account key.

#### Recurring events

- **Documented.** All occurrences share one `iCalUID` (quote above).
- **Documented.** RFC 5545 pairs the UID with the occurrence's original start. [RFC 5545, section 3.8.4.4](https://www.rfc-editor.org/rfc/rfc5545.txt): "Purpose: This property is used in conjunction with the "UID" and "SEQUENCE" properties to identify a specific instance of a recurring "VEVENT", "VTODO", or "VJOURNAL" calendar component. The property value is the original value of the "DTSTART" property of the recurrence instance."
- **Inferred.** The Google counterpart of RECURRENCE-ID is `originalStartTime`. The cross-account key for one occurrence is therefore the pair (`iCalUID`, `originalStartTime`), and `iCalUID` alone for a single event or a whole series.

#### Looking events up by it

- **Documented.** [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list), `iCalUID`: "Specifies an event ID in the iCalendar format to be provided in the response. Optional. Use this if you want to search for an event by its iCalendar ID." And [Events: get](https://developers.google.com/workspace/calendar/api/v3/reference/events/get): "Returns an event based on its Google Calendar ID. To retrieve an event using its iCalendar ID, call the events.list method using the iCalUID parameter."
- **Documented.** The search is per calendar (the path is `calendars/calendarId/events`) and cannot be mixed with a sync token. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list), `syncToken`: "There are several query parameters that cannot be specified together with nextSyncToken to ensure consistency of the client state. These are: iCalUID, orderBy, privateExtendedProperty, q, sharedExtendedProperty, timeMin, timeMax, updatedMin"
- **Inferred.** A dashboard that already syncs each calendar has the `iCalUID` of every event locally and can match without calling the search.

#### Caveats

- **Documented.** The same meeting carries different private values per copy (`transparency`, reminders, colour), and guests' local edits are not shared (quotes in sections 1 and 4). Two copies with the same `iCalUID` may show different titles or times if one guest edited their copy.
- **Documented.** `self`, `organizer.self` and `responseStatus` differ per copy by design. The person can have accepted in one account and not answered in the other.
- **Inferred.** Within one account, the same event can appear twice: once on the account's own calendar and once on a shared calendar that is also invited. Same `iCalUID`, two calendars.
- **Documented.** Some copies are deliberately detached. [Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), `privateCopy`: "If set to True, Event propagation is disabled." And [Events: import](https://developers.google.com/workspace/calendar/api/v3/reference/events/import): "This operation is used to add a private copy of an existing event to a calendar."
- **Unverified.** `iCalUID` behaviour after a "this and following" split (section 6), for an event the person copied by hand to another calendar, and for `fromGmail` events created separately in two accounts from two emails about the same booking.
- **Unverified.** That every calendaring system sending invitations keeps the UID stable. RFC 5545 requires it, Google does not vouch for other vendors.

#### Access needed and fallback

- Read. `iCalUID` is part of the event resource.
- Fallback when `iCalUID` does not match but the events look identical: compare start, end, title and organizer address, and present the merge as a suggestion.

### Cross-cutting access conditions

#### A. Current Calendar API OAuth scopes

- **Documented.** Full list as published. [Choose Google Calendar API scopes](https://developers.google.com/workspace/calendar/api/auth) (page dated 2026-09-03): "The Calendar API supports the following scopes:"

| Scope (prefix `https://www.googleapis.com/auth/`) | Meaning, verbatim |
|---|---|
| `calendar` | "See, edit, share, and permanently delete all the calendars you can access using Google Calendar." |
| `calendar.readonly` | "See and download any calendar you can access using your Calendar." |
| `calendar.freebusy` | "View your availability in your calendars." |
| `calendar.events` | "View and edit events on all your calendars." |
| `calendar.events.readonly` | "View events on all your calendars." |
| `calendar.settings.readonly` | "View your Calendar settings." |
| `calendar.addons.execute` | "Run as a Calendar add-on." |
| `calendar.addons.current.event.read` | "See the events you open in Google Calendar." |
| `calendar.addons.current.event.write` | "Edit the events you open in Google Calendar." |
| `calendar.events.owned` | "See, create, change, and delete events on Google calendars you own." |
| `calendar.events.owned.readonly` | "See the events on Google calendars you own." |
| `calendar.events.freebusy` | "See the availability on Google calendars you have access to." |
| `calendar.app.created` | "Make secondary Google calendars, and see, create, change, and delete events on them." |
| `calendar.calendarlist` | "See, add, and remove Google calendars you're subscribed to." |
| `calendar.calendarlist.readonly` | "See the list of Google calendars you're subscribed to." |
| `calendar.calendars` | "See and change the properties of Google calendars you have access to, and create secondary calendars." |
| `calendar.calendars.readonly` | "See the title, description, default time zone, and other properties of Google calendars you have access to." |
| `calendar.acls` | "See and change the sharing permissions of Google calendars you own." |
| `calendar.acls.readonly` | "See the sharing permissions of Google calendars you own." |
| `calendar.events.public.readonly` | "See the events on public calendars." |

- **Documented.** Which methods accept which scope (read from each method page): `events.list`, `events.get`, `events.instances`, `events.watch` accept `calendar.readonly`, `calendar`, `calendar.events.readonly`, `calendar.events`, `calendar.app.created`, `calendar.events.freebusy`, `calendar.events.owned`, `calendar.events.owned.readonly`, `calendar.events.public.readonly`. `events.patch`, `events.update`, `events.insert`, `events.delete`, `events.import` accept `calendar`, `calendar.events`, `calendar.app.created`, `calendar.events.owned`. `calendarList.list` and `calendarList.watch` accept `calendar.readonly`, `calendar`, `calendar.calendarlist`, `calendar.calendarlist.readonly`. `freebusy.query` accepts `calendar.readonly`, `calendar`, `calendar.events.freebusy`, `calendar.freebusy`.
- **Inferred.** Narrowest read set for the dashboard: `calendar.calendarlist.readonly` plus `calendar.events.readonly` (all calendars) or `calendar.events.owned.readonly` (owned calendars only). The single broader alternative is `calendar.readonly`. Narrowest write addition for replies: `calendar.events.owned`.
- **Documented.** Asking for two scopes brings a per-scope consent screen, and the person may grant only one. [How to handle granular permissions](https://developers.google.com/identity/protocols/oauth2/resources/granular-permissions): "Granular permission consent screens are displayed when applications request both Sign-In and non-Sign-In scopes, or more than one non-Sign-In scope." and "the application must check what scopes are granted by the users and can't assume users grant all requested scopes."
- **Documented.** Google asks for the narrowest scope. [Sensitive scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification): "For example, an app that only reads data must not request access to read, write, and delete content when a more narrow scope is available for the API and its related endpoints."

#### B. Sensitive or restricted?

- **Documented.** No Calendar scope is restricted. [Restricted Scopes](https://support.google.com/cloud/answer/13464325?hl=en) opens with "The following scopes are categorized as "restricted"" and lists scopes for the Gmail API, Google Drive API, Google Fit API, Google Chat API, Data Portability API, Photos Ambient API and Google Health API. No `calendar` scope is in the list.
- **Documented.** Reading calendar events is sensitive. [Sensitive scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification): "Examples of sensitive scopes include reading events stored in Google Calendar, storing a new contact in Google Contacts, or deleting a YouTube video."
- **Documented.** The class of each individual scope is shown only in the console. [OAuth App Verification Help Center](https://support.google.com/cloud/answer/13463073?hl=en): "When you add scopes to your project, scope categories (non-sensitive, sensitive, or restricted) are indicated automatically in the Google Cloud Console." [OAuth 2.0 Scopes for Google APIs](https://developers.google.com/identity/protocols/oauth2/scopes): "Sensitive scopes require review by Google and have a sensitive indicator on the Google Cloud Console's OAuth consent screen configuration page."
- **Unverified.** The class of each granular scope (for example whether `calendar.calendarlist.readonly`, `calendar.freebusy` or `calendar.settings.readonly` is non-sensitive). The public scope pages carry no per-scope label for Calendar. Plan on the event-reading scopes being sensitive.
- **Documented.** Definitions. [Manage App Data Access](https://support.google.com/cloud/answer/15549135?hl=en): "Non-Sensitive - These scopes relate to access to specific read-only data. Sensitive - Sensitive scopes are scopes that request access to private user data. Restricted - Restricted scopes are scopes that request access to highly sensitive user data. For example, user’s email data. Requesting for sensitive or restricted scopes will require you to go through the verification process."

#### C. What a publicly distributed app must do (verification)

- **Documented.** [OAuth App Verification Help Center](https://support.google.com/cloud/answer/13463073?hl=en): "Apps that request access to scopes categorized as sensitive or restricted must complete Google's OAuth app verification before being granted access."
- **Documented.** What must exist. [Verification requirements](https://support.google.com/cloud/answer/13464321?hl=en): "The homepage must be hosted on a verified domain you own", "Your homepage can not be only a login page", "The Privacy Policy must be linked from the OAuth consent screen on the Google API Console", and "You must verify that you own all domains listed in your Authorized domains section of the OAuth consent screen editor."
- **Documented.** Justification and a video per client. [Manage App Data Access](https://support.google.com/cloud/answer/15549135?hl=en): "If your app is requesting any sensitive or restricted scopes, you will need to explain how your app will use these scopes. This information should include how you will use the data you receive and why more limited scopes aren’t sufficient for your use case." and "Your video must include all OAuth clients that you assigned to this project." For this product that means the Mac, Windows and iPhone clients.
- **Documented.** Duration, with two different figures. [Sensitive scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification): "The sensitive scope verification process can take up to 10 days to complete." [Unverified apps](https://support.google.com/cloud/answer/7454865?hl=en): "Depending on the sensitivity of the data being requested, verification might require several months for the app to complete."
- **Documented.** Restricted-scope extras do not apply. The annual security assessment is tied to restricted scopes: [Restricted scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification): "Apps accessing restricted data from or through a third-party server must undergo an annual security assessment by a Google-approved third party."
- **Documented.** Changes trigger a new review. [Unverified apps](https://support.google.com/cloud/answer/7454865?hl=en): "Note: If you change your client or use new scopes after verification, you might have to go through verification again." Adding the write scope later is such a change.
- **Documented.** Policy applies even without verification. [When is verification not needed](https://support.google.com/cloud/answer/13464323?hl=en): "Note: All apps that integrate with Google APIs are required to comply with Google’s API Services User Data Policy regardless of whether they have been verified."
- **Documented.** Separate projects. [OAuth 2.0 Policies](https://developers.google.com/identity/protocols/oauth2/policies) has a section titled "Use separate projects for testing and production".

#### D. Limits while unverified or in "Testing"

- **Documented.** Testing status. [Manage App Audience](https://support.google.com/cloud/answer/15549945?hl=en): "Projects configured with a publishing status of Testing are limited to up to 100 test users listed in the OAuth consent screen." and "Authorizations by a test user will expire seven days from the time of consent. If your OAuth client requests an offline access type and receives a refresh token, that token will also expire." and "Google will display a warning message before allowing a specified test user to authorize scopes requested by your project's OAuth clients."
- **Documented.** Same rule from the token side. [Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2): "A Google Cloud Platform project with an OAuth consent screen configured for an external user type and a publishing status of "Testing" is issued a refresh token expiring in 7 days, unless the only OAuth scopes requested are a subset of name, email address, and user profile".
- **Documented.** In production but unverified. [Manage App Audience](https://support.google.com/cloud/answer/15549945?hl=en): "Google will display an Unverified apps warning message if your project's OAuth clients request authorization of scopes considered sensitive or restricted before your project has completed verification for those scopes." and "The user cap limits the number of users that can grant permission to your app when requesting unapproved sensitive or restricted scopes. The user cap applies over the entire lifetime of the project, and it cannot be reset or changed." The cap: "100 new users in total, after the app presents the unverified app screen".
- **Inferred.** The seven-day expiry is stated for Testing only. An app published "In production" but not yet verified shows the warning and counts against the 100-user cap, without the seven-day expiry.
- **Documented.** Small audiences may stay unverified. [When is verification not needed](https://support.google.com/cloud/answer/13464323?hl=en): "Limited Audience apps: If the app is intended for a limited audience (fewer than 100 users), you and your limited number of users can continue using the app without going through verification(users will be allowed to click through “unverified app” warning screens during sign-in)."
- **Documented.** A third audience type now exists, limited to one account. [Manage App Audience](https://support.google.com/cloud/answer/15549945?hl=en): "Projects configured with a user type of Personal limit authorization requests exclusively to the single Google Account that created the application." and "Personal mode apps do not require OAuth app verification, are not subject to the OAuth user cap or 7-day test user token expiration, and do not display the unverified app screen." and "Personal mode is a one-time selection when configuring a new application: once a project is configured with a user type of Personal, it cannot be changed to External or Internal". Because it accepts a single account, it does not fit a dashboard that combines several Google accounts in one app registration.
- **Documented.** New-user rate limits apply even to verified apps. [OAuth Application Rate Limits](https://support.google.com/cloud/answer/9028764?hl=en): "A new user authorization rate limit that limits how quickly your application can get new users."

#### E. Things outside the app's control that block an account

- **Documented.** Workspace administrators can block or restrict third-party access to Calendar. [Control which apps access Google Workspace data](https://knowledge.workspace.google.com/admin/apps/control-which-apps-access-google-workspace-data?hl=en): "For example, if you set Calendar access as Restricted, only internal and third-party apps configured with a Trusted or Specific Google data access setting can access Calendar data." The error seen by the app: [OAuth 2.0 for Desktop Apps](https://developers.google.com/identity/protocols/oauth2/native-app), `admin_policy_enforced`: "The Google Account is unable to authorize one or more scopes requested due to the policies of their Google Workspace administrator."
- **Documented.** Advanced Protection. [Manage App Audience](https://support.google.com/cloud/answer/15549945?hl=en): "A Google Workspace may control which third-party apps access its data or an account enrolled in Advanced Protection may block most non-Google apps."
- **Documented.** Refresh tokens can die. [Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2): "A refresh token might stop working for one of these reasons:", among them "The refresh token has not been used for six months." and "The user account has exceeded a maximum number of granted (live) refresh tokens." Also: "There is currently a limit of 100 refresh tokens per Google Account per OAuth 2.0 client ID. If the limit is reached, creating a new refresh token automatically invalidates the oldest refresh token without warning."
- **Documented.** Revocation is project-wide. [OAuth 2.0 for Desktop Apps](https://developers.google.com/identity/protocols/oauth2/native-app): "Revocation removes all OAuth 2.0 scopes previously granted to a project, invalidating any issued access or refresh tokens for all clients registered under that project." If the Mac, Windows and iPhone clients share one project, removing access on one device removes it on all.

#### F. OAuth for an installed app on each platform

**Desktop (Mac and Windows)**

- **Documented.** One client type covers both. [Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2): "For Desktop apps (such as Windows, macOS, or Linux applications or CLI tools), use the Desktop app application type."
- **Documented.** System browser plus a local redirect. [OAuth 2.0 for Desktop Apps](https://developers.google.com/identity/protocols/oauth2/native-app) (page dated 2026-12-10): "The main difference is that desktop apps must open the system browser and supply a local redirect URI (such as a loopback IP address) to handle responses from Google's authorization server."
- **Documented.** Loopback is the recommended redirect on desktop. Same page, "Loopback IP address (macOS, Linux, Windows desktop)": "To receive the authorization code using this URL, your application must be listening on the local web server. That is possible on many, but not all, platforms. However, if your platform supports it, this is the recommended mechanism for obtaining the authorization code." Redirect value: "http://127.0.0.1:port or http://[::1]:port".
- **Documented.** Public client with PKCE. Same page: "Desktop apps are public clients and cannot keep secrets confidential. Always use PKCE (Proof Key for Code Exchange) when requesting authorization codes."
- **Documented.** Embedded web views are refused. Same page, `disallowed_useragent`: "The authorization endpoint is displayed inside an embedded user-agent disallowed by Google's OAuth 2.0 Policies. iOS and macOS developers may encounter this error when opening authorization requests in WKWebView." Policy text: [OAuth 2.0 Policies](https://developers.google.com/identity/protocols/oauth2/policies): "A developer must not direct a Google OAuth 2.0 authorization request to an embedded user-agent under the developer's control."
- **Documented.** No incremental authorization. Same page: "Note: Incremental authorization is not supported for installed apps or devices." and "Note: incremental authorization with installed apps is not supported due to the fact that the client cannot keep the client_secret confidential." To start with read access and add write access later, a desktop client must send a new request listing every scope it wants.
- **Documented.** Refresh tokens. Same page: "Note that refresh tokens are always returned for installed applications."
- **Documented, with an ambiguity.** Custom URI schemes. In the redirect table: "Note : Custom URI schemes are no longer supported on Android and Chrome apps." In the "App redirect methods" section, without a platform qualifier: "Important: Custom URI schemes are no longer supported due to the risk of app impersonation." Read together, loopback is the safe choice on Mac and Windows.
- **Documented.** Manual copy and paste is gone. Same page: "The manual copy/paste option, also referred to as an out of band (OOB) redirect method, is no longer supported."

**iPhone**

- **Documented.** Own client type and Google's library. [Access Google APIs in an iOS app](https://developers.google.com/identity/sign-in/ios/api-access): "You can use the Google Sign-In library, which implements the OAuth 2.0 flow for you, to get access tokens for the signed-in user." Setup: "Select the iOS application type." and "Enter the bundle identifier for your app." and "Add the reversed client ID URL scheme (for example, com.googleusercontent.apps.1234567890-abcdef) to your app's Info.plist to handle authorization redirects."
- **Documented.** Adding scopes later is supported on iOS. Same page: "If your app needs additional permissions for a specific interaction, use addScopes:presentingViewController:completion or addScopes:presentingWindow:completion to request them from the user."
- **Documented.** Token refresh is handled by the library. Same page: "To ensure your Google API calls use valid access tokens, wrap them in a refreshTokensIfNeededWithCompletion: block to handle token expiration and renewal."
- **Documented.** Loopback is not available on iOS. [Loopback IP Address flow Migration Guide](https://developers.google.com/identity/protocols/oauth2/resources/loopback-migration): "The loopback IP address flow is being deprecated for iOS, Android, and Chrome OAuth application types, but will continue to be supported on desktop apps."
- **Documented.** Optional app attestation. [Access Google APIs in an iOS app](https://developers.google.com/identity/sign-in/ios/api-access): "When you enable App Check, Apple's App Attest service is used to verify that OAuth 2.0 requests originating from your OAuth client are genuine and come from your app".
- **Documented.** The same library also targets Mac, with the iOS client type. [Get started with Google Sign-In for iOS and macOS](https://developers.google.com/identity/sign-in/ios/start-integrating): "For iOS and macOS apps the OAuth client ID application type must be configured as iOS." and "Your application must be signed with a certificate issued by Apple to run natively on macOS and iOS devices in order to store credentials using Keychain." So a Mac app has two documented routes: Desktop client with loopback, or this library.
- **Unverified.** How Google's iOS library handles several Google accounts signed in at once in one app. The pages read describe "the signed-in user" in the singular.

#### G. Learning of changes: incremental sync, push, quotas

**Incremental sync**

- **Documented.** [Synchronize resources efficiently](https://developers.google.com/workspace/calendar/api/guides/sync): "Initial full sync is performed once at the very beginning in order to fully synchronize the client’s state with the server’s state. The client will obtain a sync token that it needs to persist. Incremental sync is performed repeatedly and updates the client with all the changes that happened ever since the previous sync."
- **Documented.** The token is on the last page only. Same page: "If the result set is too large and the response gets paginated, then the nextSyncToken field is present only on the very last page."
- **Documented.** Token loss means starting over. Same page: "the server will respond to an incremental request with a response code 410. This should trigger a full wipe of the client’s store and a new full sync."
- **Documented.** Expanded occurrences can be synced. The guide's own example uses "GET /calendars/primary/events?maxResults=10&singleEvents=true&syncToken=CPDAlvWDx70CEPDAlvWDx".
- **Documented.** The calendar list syncs the same way, but stays silent on some changes. [CalendarList: list](https://developers.google.com/workspace/calendar/api/v3/reference/calendarList/list), `syncToken`: "If only read-only fields such as calendar properties or ACLs have changed, the entry won't be returned."
- **Documented, with a tension.** Time windows. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list) forbids `timeMin` and `timeMax` together with a sync token, and the guide says "Each list request should use the same set of query parameters, including the initial request." Yet the guide's sample sets a lower time bound on the first full sync, with the code comment "Sync tokens aren't compatible with most filters, but you may want to limit your full sync to only a certain date range." See Open points.
- **Documented.** Page sizes. [Events: list](https://developers.google.com/workspace/calendar/api/v3/reference/events/list), `maxResults`: "By default the value is 250 events. The page size can never be larger than 2500 events."
- **Documented.** Conditional reads exist. [Get specific versions of resources](https://developers.google.com/workspace/calendar/api/guides/version-resources): "Otherwise you will get a 304 (Not Modified) response code." They still count: [Calendar API and MCP server quotas](https://developers.google.com/workspace/calendar/api/guides/quotas): "Non-billed responses, such as 304 Not Modified and 4xx or 5xx error responses, still count toward 1-minute rate-limit quotas."

**Push notifications**

- **Documented.** They need a public HTTPS server. [Push notifications](https://developers.google.com/workspace/calendar/api/guides/push): "Set up your receiving URL or "webhook" callback receiver. This is an HTTPS server that handles the API notification messages that are triggered when a resource changes." and "An address property string set to the URL that listens and responds to notifications for this notification channel. This is your webhook callback URL, and it must use HTTPS." and "the Google Calendar API is able to send notifications to this HTTPS address only if there's a valid SSL certificate installed on your web server. Invalid certificates include: Self-signed certificates."
- **Documented.** Google frames this as a server feature. [Calendar API and MCP server quotas](https://developers.google.com/workspace/calendar/api/guides/quotas): "Server-side applications can register for push notifications so Calendar notifies your app when something of interest happens."
- **Inferred.** An app that runs only on the person's Mac, PC and iPhone, with no server of its own, cannot receive these and must poll with sync tokens.
- **Documented.** A notification carries no data. [Push notifications](https://developers.google.com/workspace/calendar/api/guides/push): "Notification messages posted by the Google Calendar API to your receiving URL do not include a message body. These messages do not contain specific information about updated resources, you will need to make another API call to see the full change details."
- **Documented.** One channel per calendar, renewed by hand. Same page: "Events and ACLs are per-calendar If you want to get notified about all event or ACL changes for calendars A and B, you need to separately subscribe to the events/ACL collections for A and for B." and "Currently, there's no automatic way to renew a notification channel." Default lifetime: [Events: watch](https://developers.google.com/workspace/calendar/api/v3/reference/events/watch), `params.ttl`: "The time-to-live in seconds for the notification channel. Default is 604800 seconds."
- **Documented.** Not reliable enough to drop polling. [Push notifications](https://developers.google.com/workspace/calendar/api/guides/push): "Notifications are not 100% reliable. Expect a small percentage of messages to get dropped under normal working conditions."
- **Documented.** New access is not announced. Same page: "you won’t be notified when you gain access to a new collection (for example, a new calendar) although you will be notified if that calendar is added to the calendar list".

**Quotas**

- **Documented.** [Calendar API and MCP server quotas](https://developers.google.com/workspace/calendar/api/guides/quotas) (page dated 2026-12-12), table of usage limits: "Per minute per project" is "10,000 requests" and "Per minute per user per project" is "600 requests", with "Quotas are calculated per minute using a sliding window."
- **Documented.** Polling advice from Google. Same page: "Avoid repeatedly polling every calendar of interest, which quickly consumes your quota. For example, if your application has 5,000 users and polls each user's calendar once a minute, it requires a per-minute quota of at least 5,000 before doing any work." and "If you need to perform an operation on a regular basis, vary the interval by ±25%."
- **Inferred.** The per-user limit applies to each connected Google account separately, so one person with several accounts is far below it. The per-project limit is shared by every installation of the app, because all installations use the same Cloud project: with a publicly distributed app, 10,000 requests a minute is divided among all users and all their calendars.
- **Documented.** Over quota. Same page: "If quota is exceeded, you're rate limited and you'll receive a 403 usageLimits status code or a 429 usageLimits status code in response to your queries." Remedy: "we recommend your code catches the exception and uses a truncated exponential backoff".
- **Documented.** `patch` costs more. [Events: patch](https://developers.google.com/workspace/calendar/api/v3/reference/events/patch): "Note that each patch request consumes three quota units; prefer using a get followed by an update."
- **Documented.** Separate product-side limits exist. [Handle API errors](https://developers.google.com/workspace/calendar/api/guides/errors), "403: Calendar usage limits exceeded": "The user reached one of the Google Calendar limits in place to protect Google users and infrastructure from abusive behavior."

#### H. New in 2026: usage tiers and the Workspace AI Tools Addendum

These pages are recent and change what a third-party app must plan for. They were not among the leads.

- **Documented.** A tier model now governs the Calendar API. [Calendar API and MCP server quotas](https://developers.google.com/workspace/calendar/api/guides/quotas): "Standard Tier: Enabled by default at no cost for all new and existing Cloud projects, with published usage limits." and "Starting April 1, 2027, unenrolled projects revert to Standard Tier limits, and excess requests are throttled. Usage on this tier never produces charges on a Google Cloud bill."
- **Documented.** Quota increases now need a paid tier or an internal-use exception. [Usage tiers and quotas for Google Workspace APIs and MCP servers](https://developers.google.com/workspace/guides/quota-usage-tiers) (page dated 2026-12-09): "Submitting quota increase requests isn't possible on the Standard Tier." and "We expect that less than 1% of active Google Workspace developers will need to move beyond the Standard Tier".
- **Documented.** AI-driven access is steered to Google's MCP servers. Same page: "External AI agents or similar access tools accessing Google Workspace data must use Google Workspace MCP servers or the Google Workspace command-line interface." with enforcement "February 1, 2027", and "Starting February 1, 2027, external AI agents or similar access tools that call Google Workspace REST APIs directly instead of MCP are limited to Standard Tier quotas, regardless of the tier selected."
- **Documented.** Non-AI apps are told they are unaffected by the MCP client marking. [Google Calendar API release notes](https://developers.google.com/workspace/calendar/release-notes), October 12, 2026: "Apps and integrations that are not AI agents, like those that only call Google Workspace REST APIs, are not affected by this change."
- **Documented.** The contract text is broader than "AI agents". [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/) (last modified November 24, 2026, effective February 1, 2027): "“GWS Access Tool” means any AI Agent, AI Harness, software, application, AI model, service employing an AI model, or other tool that can be used to obtain or access user data via a GWS Access Point." Term 1: "The GWS Access Tool must use a Google MCP where the GWS Access Tool is or is driven by an AI Agent, an AI Harness or an AI model or service employing an AI model."
- **Documented.** Prohibitions in the same addendum that touch a dashboard that stores calendar data. Term 2: "You may not engage in any of the activities (a) - (g) below: a. Store any user data obtained via GWS Access Tools, including via a Google MCP, in a manner prohibited by the GWS API Policies, or otherwise process user data for any purpose other than to fulfill active, user-authorized tasks;" ... "d. Retain any user data obtained via GWS Access Tools or any Google Technical Information after you have disconnected the GWS Access Tool or revoked its access to the GWS Access Point(s);" ... "g. Use any user data or Google Technical Information to develop a product or service that is similar to a GWS Service."
- **Inferred.** A dashboard that only reads and shows events through the REST API is not "driven by" an AI model and falls outside term 1. If the product ever puts an AI model in front of the calendar data, term 1 applies from February 1, 2027. Terms 2(a), 2(d) and 2(g) are written for any "GWS Access Tool" and need a legal reading. See Open points.

#### I. Other documented ways to read a Google calendar (fallbacks without OAuth scopes)

- **Documented.** A read-only feed per calendar. [Sync your calendar with another computer application](https://support.google.com/calendar/answer/37648?hl=en): "When you add your secret address to your preferred application, you give the application read-only access, meaning you can't edit or create events." Steps: "In the "Secret address in iCal format" section, copy the link." Limit: "If you have a work or school account, and can’t find the secret address for your calendar, your administrator may not allow you to share your calendar."
- **Inferred.** That feed is one URL per calendar, pasted by hand, read-only, and outside the OAuth and verification conditions above. Which event properties it carries was not researched here.

#### J. Side note: Google calendars added to Apple's system accounts

Apple's side is not researched here. Google's own help page says this much:

- **Documented.** [Add Google Calendar events to Apple Calendar](https://support.google.com/calendar/answer/99358?hl=en): "You can add Google Calendar events to your Apple calendar on your Mac, iPhone, or iPad."
- **Documented.** Not every calendar comes across by default. Same page, under the heading "Which calendars are automatically synced", two items: "Any calendars that you find under "My Calendars" in Google Calendar on your computer" and "Birthdays". For the rest, under "Sync other calendars": "On your computer, visit the Calendar sync page." then "Check or uncheck the names of any calendars."
- **Documented.** Known gaps. Same page, under "Google Calendar features that don't work on Apple Calendar": "Email notifications for events", "Create new Google calendars", "Room Scheduler".
- **Inferred.** Calendars shared with the person or subscribed (the "Other calendars" group) may be missing from Apple's system store unless the person ticks them on Google's sync page. A dashboard reading Google calendars through Apple's store could therefore see fewer calendars than one reading the Google API.

### Open points

Not confirmed from a primary source.

1. **Sensitivity class of each Calendar scope.** Google publishes it only in the Cloud console. Known: no Calendar scope is restricted, and reading events is given as an example of a sensitive scope. Unknown: whether `calendar.calendarlist.readonly`, `calendar.freebusy`, `calendar.events.freebusy` or `calendar.settings.readonly` are non-sensitive. Someone with a Cloud project should read the labels on the Data Access page.
2. **Meaning of "calendars you own"** for `calendar.events.owned` and `calendar.events.owned.readonly`: data owner only, or any calendar where the role is `owner`. Also whether the primary calendar is covered (inferred yes).
3. **"This and following events."** The current Recurring events guide does not describe how the split is represented, whether the new series gets a new id, or whether it keeps the `iCalUID`.
4. **`htmlLink` on iPhone, Mac and Windows.** No documented behaviour beyond "Google Calendar Web UI". No documented way to open a given event in the Google Calendar app. No documented way to choose which signed-in account the web UI uses.
5. **Who cancelled.** No field distinguishes an organizer's cancellation from the person removing the event. Using the presence of details as a hint is an inference.
6. **How long cancelled entries and sync tokens last.** The API pages give no duration. The 30-day trash is a UI statement and is not tied to the API.
7. **Notifications on a reply.** Whether `sendUpdates=none` on a guest's reply stops the organizer's email.
8. **Reply scope on recurring events.** No Google example of replying to one occurrence or to a whole series through the API. Both are inferred from the general rules on instances and exceptions.
9. **Hidden and pending invitations.** What `showHiddenInvitations` returns, and whether invitations withheld by the "Only if the sender is known" or "When I respond in email" settings are reachable through the API at all.
10. **Calendar kinds.** No documented field for URL subscriptions, holiday calendars or other Google-provided calendars. Id patterns are undocumented apart from one Apps Script example. Whether a "Birthdays" entry appears in the calendar list, and where birthday events are returned, is not stated.
11. **Declined events.** Whether the `showDeclinedEvents` setting affects API results, and whether a declined event counts as busy in `freebusy.query`.
12. **`hangoutLink` coverage.** The description still says "Google Hangout". Whether it is always set for Google Meet is not stated.
13. **Time-bounded first sync.** The list reference forbids `timeMin`/`timeMax` with a sync token and the guide asks for identical parameters on every request, while the guide's own sample bounds the first full sync by date. Whether a bounded first sync yields a usable sync token, and how far `singleEvents=true` expands a never-ending series without `timeMax`, need a test.
14. **Several Google accounts in Google's iOS sign-in library.** Not addressed on the pages read.
15. **Workspace AI Tools Addendum.** Whether terms 2(a), 2(d) and 2(g) constrain a non-AI dashboard that caches calendar data locally, and whether a calendar dashboard counts as "similar to a GWS Service". This is a legal question, not a documentation one.
16. **Verification duration.** Google states both "up to 10 days" and "might require several months".
17. **Custom URI scheme redirects on desktop.** The Desktop Apps page carries one statement limited to Android and Chrome apps and another without qualifier.

### Where the pages contradicted the leads or prior expectations

- **`sendUpdates` default.** The patch, update and delete pages (dated 2026-12-04) and the insert page say "The default is externalOnly." The expectation, from memory, was that no notification was sent by default.
- **Reply with a note is not UI-only.** `attendees[].comment` is a writable API field.
- **`dataOwner` exists.** The calendar list and calendar resources expose the owner's address for secondary calendars (since November 2025), which the leads did not include. `accessRole: "owner"` alone does not mean "mine".
- **A new access level.** `writerWithoutPrivateAccess` (July 2026) sits between `reader` and `writer`.
- **The Recurring events guide has no section on changing all following occurrences.** Only a warning mentions "this and following". The expectation, from memory of an older version, was a documented two-request procedure.
- **The push guide does not ask for a registered or verified domain.** It asks only for HTTPS with a valid certificate. The expectation, from memory, was a domain verification step.
- **The scopes page has no sensitivity column.** The "sensitive scopes" lead resolves to the console, not to a public table.
- **More scopes than expected**, including `calendar.app.created`, `calendar.calendars`, `calendar.acls`, `calendar.events.public.readonly`, and add-on scopes.
- **A "Personal" audience type** (single account, no verification) now sits beside "External" and "Internal".
- **Usage tiers, a Calendar MCP server (with a `respond_to_event` tool) and the Workspace AI Tools Addendum** all appeared during 2026 and bring dated obligations (February 1, 2027 and April 1, 2027).
- **Event labels.** `eventLabelId` supersedes `colorId` (July 2026). Not needed for the eight capabilities, noted because it changes the event resource.
- **Leads confirmed as written:** `attendees[].responseStatus`, `attendees[].self`, `transparency`, `status`, `recurrence`, `recurringEventId`, `originalStartTime`, `htmlLink`, `iCalUID`, `hangoutLink`, `conferenceData.entryPoints`, `eventType`, `showDeleted`, `singleEvents`, `syncToken`, the `iCalUID` list parameter, `events.instances`, `events.patch` with `sendUpdates`, `accessRole`, `primary`.

---

## Part B. iCloud: full findings

Original title: iCloud calendars: what an independent app can do with a calendar event.

Research from primary sources only. Access date for every page: **2026-12-18**.

### How to read this document

Each claim carries one label:

- **Documented by Apple**: an Apple page, Apple-shipped SDK header or Apple-shipped scripting dictionary says it.
- **Standard only**: an IETF RFC or an Apple-authored extension spec for Apple's open-source Calendar Server defines it, but no Apple page confirms that iCloud behaves that way.
- **Inferred**: follows from documented facts, but no source states it in these words.
- **Unverified / undocumented**: no primary source found.

Source notes:

- developer.apple.com pages were read through their JSON form (`https://developer.apple.com/tutorials/data/documentation/<path>.json`). Links below point at the human-readable page.
- Quotations are verbatim. Text taken from an RFC table cell is rejoined across the cell's line breaks.
- "SDK header" means the header shipped in Xcode 27.1 (`MacOSX.sdk` / `iPhoneOS.sdk`, `EventKit.framework/Headers`, `EventKitUI.framework/Headers`). These are Apple-authored but have no public URL.
- "Calendar scripting dictionary" means `/System/Applications/Calendar.app/Contents/Resources/iCal.sdef` on macOS 27.0.1.
- RFCs were read from `https://www.rfc-editor.org/rfc/rfcNNNN.txt`.
- Apple-authored extension specs were read from `https://github.com/apple/ccs-calendarserver/tree/master/doc/Extensions`.
- Pages that could not be fetched are listed under "Open points" and are not cited as evidence.

---

### 1. Access routes per platform

#### 1.1 Overview

| Route | Mac | Windows PC | iPhone | Open to an independent app? |
|---|---|---|---|---|
| EventKit (on-device calendar database) | Yes | **No** | Yes | Yes, with the person's permission |
| EventKitUI (system event views) | Mac Catalyst only, not native AppKit | No | Yes | Yes |
| CalDAV with an app-specific password | Yes | Yes | Yes | Yes for the credential; the CalDAV endpoint itself is undocumented |
| "Authorize the app using your Apple Account" (delegated access) | Supported apps only | Supported apps only | Supported apps only | **Gated**: only "supported third-party apps" |
| iCloud for Windows → classic Outlook | n/a | Yes (user-facing sync) | n/a | No Apple API; Outlook holds the data |
| iCloud.com in a browser | Yes | Yes | No (tablet or computer only) | No API; user-facing only |
| Public calendar link (read-only feed) | Yes | Yes | Yes | Yes, per calendar, if the owner turns it on |
| Calendar scripting (Apple events) | Yes | No | No | Yes, with Automation permission |
| CloudKit / Sign in with Apple | n/a | n/a | n/a | Do not expose iCloud Calendar data |

#### 1.2 EventKit (Mac and iPhone)

- **Documented by Apple**: EventKit exists on Apple platforms only. [EventKit](https://developer.apple.com/documentation/eventkit): platforms listed are "iOS 4.0; iPadOS 4.0; Mac Catalyst 13.1; macOS 10.8; visionOS 1.0; watchOS 2.0"; "The EventKit framework provides access to calendar and reminders data so people can create, retrieve, and edit calendar items in your app."
- **Documented by Apple**: there is **no read-only level**. Reading needs full access, which is read and write. [Accessing the event store](https://developer.apple.com/documentation/eventkit/accessing-the-event-store): "Your app can’t request read-only access to either events or reminders. To read events or reminders from the event store, your app needs full access."
- **Documented by Apple**: three levels exist: none, write-only, full. [Discover Calendar and EventKit, WWDC23](https://developer.apple.com/videos/play/wwdc2023/10052/): "There are three levels of access that an app can have for Calendar: No access, write-only access, or full access." [Accessing the event store](https://developer.apple.com/documentation/eventkit/accessing-the-event-store): "You can request write-only access to events, which lets your app create new events but doesn’t let it read any events or other calendar information, including events your app created."
- **Documented by Apple**: full access is requested with `requestFullAccessToEvents` (iOS 17, macOS 14 and later). [requestFullAccessToEvents(completion:)](https://developer.apple.com/documentation/eventkit/ekeventstore/requestfullaccesstoevents(completion:)): "Prompts people to grant or deny read and write access to event data." and "The operating system only prompts them the first time your app requests full access to events".
- **Documented by Apple**: a usage string is mandatory. [NSCalendarsFullAccessUsageDescription](https://developer.apple.com/documentation/bundleresources/information-property-list/nscalendarsfullaccessusagedescription): "This key is required if your app uses APIs that read and write the person’s calendar data." [Accessing the event store](https://developer.apple.com/documentation/eventkit/accessing-the-event-store): "On iOS 17 or later, if your app doesn’t include usage description keys, or only includes the older `NSCalendarsUsageDescription` key for describing events access, iOS automatically denies any access request."
- **Documented by Apple**: Mac sandbox entitlement. [Accessing the event store](https://developer.apple.com/documentation/eventkit/accessing-the-event-store): "To access Calendar data, all sandboxed macOS apps must include the `com.apple.security.personal-information.calendars` entitlement." [Calendars entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.personal-information.calendars): "A Boolean value that indicates whether the app may have read-write access to the user’s calendar." and "To add this entitlement to your app, first enable the App Sandbox or Hardened Runtime capability in Xcode, and then select Calendar."
- **Documented by Apple**: Apple positions full access as exceptional. [Discover Calendar and EventKit, WWDC23](https://developer.apple.com/videos/play/wwdc2023/10052/): "For the very few apps that need to read calendar data, there is full access." and "Full access prompts will be denied more often, so be sure to handle that."
- **Documented by Apple**: EventKit exposes **every calendar account configured on the device**, not only iCloud. [Accessing Calendar using EventKit and EventKitUI](https://developer.apple.com/documentation/eventkit/accessing-calendar-using-eventkit-and-eventkitui): "In iOS 17, an app with full access can create, edit, save, delete, and fetch all events on all the user’s calendars." [EKEventStore.sources](https://developer.apple.com/documentation/eventkit/ekeventstore/sources): "An unordered array of objects that represent accounts that contain calendars." [EKSourceType](https://developer.apple.com/documentation/eventkit/eksourcetype) lists `local`, `exchange`, `calDAV` ("Represents a CalDAV or iCloud source."), `mobileMe`, `subscribed`, `birthdays`.
- **Documented by Apple**: iCloud and other CalDAV accounts share one type. [EKCalendarType.calDAV](https://developer.apple.com/documentation/eventkit/ekcalendartype/caldav): "A CalDAV or iCloud calendar."
- **Inferred**: EventKit has no public flag that says "this source is iCloud". An app can only read `EKSource.title` and `sourceType`. Telling iCloud from another CalDAV account by title is a heuristic.
- **Inferred**: because EventKit returns Google, Exchange and other device accounts too, an app that also connects to those services directly will see the same events twice.
- **Documented by Apple**: delegated accounts are excluded by default. [delegateSources](https://developer.apple.com/documentation/eventkit/ekeventstore/delegatesources): "By default, delegate event sources aren’t included in an event store’s `sources`."
- **Documented by Apple**: iCloud calendars only appear on a device where iCloud Calendar is on. [Set up iCloud for Calendar on all your devices](https://support.apple.com/guide/icloud/set-up-calendar-mme4d73a8727/icloud): "If you’re not signed in to your Apple Account on a device, or the device has the Calendars feature turned off, you won’t be able to access your iCloud calendars on the device."
- **Documented by Apple**: fetch window limit. [predicateForEvents(withStart:end:calendars:)](https://developer.apple.com/documentation/eventkit/ekeventstore/predicateforevents(withstart:end:calendars:)): "For performance reasons, this method matches only those events within a four-year time span."

#### 1.3 EventKitUI

- **Documented by Apple**: not available to native Mac (AppKit) apps. [EventKit UI](https://developer.apple.com/documentation/eventkitui): platforms listed are "iOS 4.0; iPadOS 4.0; Mac Catalyst 13.0; visionOS 1.0". [Discover Calendar and EventKit, WWDC23](https://developer.apple.com/videos/play/wwdc2023/10052/): "EventKitUI is an iOS and Mac Catalyst framework that provides view controllers for showing calendar UI in your app."
- **Documented by Apple** (SDK): the Xcode 27.1 `MacOSX.sdk` ships `EventKit.framework` but no `EventKitUI.framework`; `iPhoneOS.sdk` ships both.
- **Documented by Apple** (SDK header `EKEventViewController.h`): "EventKitUI is not supported in extensions". A widget extension cannot present these views.

#### 1.4 CalDAV with an app-specific password

- **Documented by Apple**: iCloud calendars are built on CalDAV. [iCloud data security overview](https://support.apple.com/en-us/102651) (published January 05, 2026): "Contacts and Calendars: Contacts and calendars are built on industry standards (CalDAV and CardDAV) that do not provide built-in support for end-to-end encryption."
- **Documented by Apple**: third-party apps may sign in with an app-specific password to reach iCloud calendars. [Sign in to apps with your Apple Account using app-specific passwords](https://support.apple.com/en-us/102654) (published October 08, 2025): "Some apps made by developers other than Apple ask you to sign in to your Apple Account, so that the app can access information like mail, contacts, and calendars that you store in iCloud."
- **Documented by Apple**: two-factor authentication is required. Same page: "To generate and use app-specific passwords, your Apple Account must be protected with two-factor authentication."
- **Documented by Apple**: limit of 25. Same page: "You can have up to 25 active app-specific passwords. If you need to, you can revoke passwords individually or all at once."
- **Documented by Apple**: where they are created. Same page: "Sign in to your Apple Account on account.apple.com." then "In the Sign-In and Security section, select App-Specific Passwords."
- **Documented by Apple**: revocation signs the app out. Same page: "After you revoke a password, the app using that password will be signed out of your account until you generate a new password and sign in again."
- **Documented by Apple**: a password change revokes all of them. Same page: "Any time you change or reset your primary Apple Account password, all of your app-specific passwords are revoked automatically to protect the security of your account."
- **Inferred**: an app-specific password is not scoped to calendars or to read-only. The article describes one password per app that reaches "mail, contacts, and calendars", and names no scope setting.
- **Unverified / undocumented**: Apple publishes no iCloud CalDAV server address, no discovery procedure and no list of supported CalDAV features. The app-specific password article never uses the word "CalDAV". Host names such as `caldav.icloud.com` appear only in forums.
- **Standard only**: discovery. [RFC 6764](https://www.rfc-editor.org/rfc/rfc6764.txt) defines DNS SRV records and the "/.well-known/caldav" path. Apple does not state that iCloud supports either.
- **Standard only**: what CalDAV provides. [RFC 4791](https://www.rfc-editor.org/rfc/rfc4791.txt): "This document defines extensions to the Web Distributed Authoring and Versioning (WebDAV) protocol to specify a standard way of accessing, managing, and sharing calendaring and scheduling information based on the iCalendar format."

#### 1.5 Delegated authorization ("authorize the app using your Apple Account")

- **Documented by Apple**: an OAuth-style route now exists, for supported apps only. [Access your iCloud Mail, Calendar, and Contacts in third-party apps](https://support.apple.com/en-us/121539) (published October 07, 2025): "You can access your iCloud Mail, Calendar, and Contacts in supported third-party apps across your devices after you authorize the app using your Apple Account."
- **Documented by Apple**: the flow. Same page: "When you set up an account in your supported third-party application, enter your Apple Account email address. When prompted, click Allow to authorize the app to access your data and return to the third-party app."
- **Documented by Apple**: app-specific passwords remain the fallback. Same page: "If an app doesn't support this, you can sign in using an app-specific password instead."
- **Documented by Apple**: revocation. Same page: "Choose Sign-In and Security from the side panel, then select Account Data Sharing." and "After you revoke your authorization, the app cannot access your data until you authorize it again."
- **Unverified / undocumented**: how a developer becomes "supported", which scopes exist, whether a read-only scope exists, and which protocol sits behind it. A developer.apple.com page at `/contact/request/icloud-oauth2/` redirects to an Apple sign-in page and was not read. Its existence and purpose are known only from a developer-forum thread, which is not admissible evidence here.
- **Inferred**: an independent app cannot promise this route. It must plan on app-specific passwords.

#### 1.6 Windows PC

- **Documented by Apple**: Apple's own Windows route is a sync into Outlook. [What is iCloud for Windows?](https://support.apple.com/guide/icloud-windows/what-is-icloud-for-windows-icwd3c1cca5e/icloud): "Access your iCloud Calendars and Contacts in Microsoft Outlook. When you make a change on your Windows computer, your information is updated everywhere."
- **Documented by Apple**: classic Outlook only, and an @icloud.com address is required. [Set up iCloud Calendars and Contacts in Outlook on your Windows computer](https://support.apple.com/guide/icloud-windows/calendars-and-contacts-icwa12798053/icloud): "You can view your iCloud calendars and contacts in the classic version of Microsoft Outlook." and "Before getting started, make sure you’ve set up an @icloud.com email address."
- **Documented by Apple**: an Apple device is a prerequisite. [What is iCloud for Windows?](https://support.apple.com/guide/icloud-windows/what-is-icloud-for-windows-icwd3c1cca5e/icloud): "After you set up iCloud on an iPhone, iPad, iPod touch, or Mac, you can use iCloud for Windows to access your photos, videos, calendar, files, and other important information on your Windows PC."
- **Documented by Apple**: versions. [System requirements for iCloud](https://support.apple.com/en-us/118308) (published November 12, 2026): recommended "Microsoft Windows 11", "iCloud for Windows 15", "Outlook 2021 or later"; minimum for Calendar, Contacts, Mail: "Windows 10 May 29, 2019 Update or later with iCloud for Windows 10 or later and Outlook 2021".
- **Inferred**: iCloud for Windows gives a third-party app no Apple API. An app would have to read Outlook's data through Microsoft's interfaces, which Apple does not document.
- **Documented by Apple**: iCloud.com works in a Windows browser. [Set up iCloud for Calendar on all your devices](https://support.apple.com/guide/icloud/set-up-calendar-mme4d73a8727/icloud): "You can access your iCloud calendars in a web browser on a tablet or computer." [System requirements for iCloud](https://support.apple.com/en-us/118308): "On PC: Firefox 128 or later, Google Chrome 130 or later (desktop mode only), or Microsoft Edge 130 or later".
- **Documented by Apple**: iCloud.com may be switched off. [iCloud data security overview](https://support.apple.com/en-us/102651): "When Advanced Data Protection is enabled, access to your data via iCloud.com is disabled by default."
- **Inferred**: on Windows, the routes an independent app can program against are CalDAV with an app-specific password and public calendar links. EventKit, EventKitUI and Calendar scripting do not exist there.

#### 1.7 Public calendar links (read-only feed)

- **Documented by Apple**: [Keep your calendars up to date and share them with iCloud](https://support.apple.com/guide/icloud/what-you-can-do-with-icloud-and-calendar-mm15eb200ab4/icloud): "You can also create a public calendar. Anyone who has the link can view and subscribe to it, even if they don’t use iCloud."
- **Documented by Apple**: read-only. [Share calendars on Mac](https://support.apple.com/guide/calendar/share-calendars-icl32362/mac): "People who subscribe to your public calendar can view it, but can’t change it."
- **Documented by Apple**: only the owner can publish. [Share a calendar on iCloud.com](https://support.apple.com/guide/icloud/share-a-calendar-mm6b1a9479/icloud): "Only the calendar’s owner can share and make changes to a public calendar."
- **Documented by Apple**: any compatible app can subscribe. [Share iCloud calendars on iPhone](https://support.apple.com/guide/iphone/share-icloud-calendars-iph7613c4fb/ios): "Anyone you send the URL to can use it to subscribe to the calendar using a compatible app, such as Calendar for macOS."
- **Unverified / undocumented**: which event fields the public feed carries (attendees, participation status, alarms, conference data).
- **Inferred**: the link is a bearer secret for one calendar. It cannot cover calendars shared with the person, and it cannot reply to anything.

#### 1.8 Routes that do not exist or are not open

- **Inferred**: no public iCloud Calendar web API. No Apple developer page describing one was found.
- **Documented by Apple**: CloudKit reaches an app's own containers, not Calendar. [CloudKit](https://developer.apple.com/documentation/cloudkit): "The CloudKit framework provides interfaces for moving data between your app and your iCloud containers." [CloudKit JS](https://developer.apple.com/documentation/cloudkitjs): "Provide access from your web app to your CloudKit app’s containers and databases."
- **Documented by Apple**: Sign in with Apple is authentication only. [Sign in with Apple](https://developer.apple.com/documentation/signinwithapple): "Provide users the ability to sign in to your apps and websites using their Apple Account."
- **Documented by Apple**: iCloud.com calendar is not offered on a phone. [Use Calendar on iCloud.com](https://support.apple.com/guide/icloud/use-calendar-on-icloudcom-mmd67283e4/icloud): "Note: You need to be on a tablet or computer to use Calendar on iCloud.com."

---

### 2. Summary table

| Capability | Via EventKit (Mac, iPhone) | Via CalDAV | On Windows PC | Main limit | Fallback |
|---|---|---|---|---|---|
| 1. Reply to an invitation | Read only (`participantStatus` has no setter). System view `EKEventViewController` lets the person reply on iPhone and Mac Catalyst. | Attendee changes own `PARTSTAT` by PUT; server sends the reply. Per occurrence through an overridden component. **Standard only**. | CalDAV only. Otherwise the person replies in Outlook or iCloud.com. | No public reply API in EventKit; no native Mac view; iCloud's CalDAV scheduling is undocumented. | Show the status; hand the person to Calendar, iCloud.com or the invitation email. |
| 2. Mine vs shared vs subscribed | `type`, `isSubscribed`, `allowsContentModifications`, `isImmutable`, `source.sourceType`, `isDelegate`. **No "shared with me" property.** | `CS:shared` / `CS:shared-owner` resource types, `CS:invite`, `DAV:owner`. **Standard only**. | CalDAV only. | A read-write calendar shared with me looks like my own in EventKit. | Let the person mark calendars as theirs; treat read-only as "not mine". |
| 3. Video-call link | No conference property. `url`, `location`, `structuredLocation.title`, `notes` are readable. Provider API is write-side only. | `CONFERENCE` (RFC 7986), `URL`, `LOCATION`. **Standard only**. | CalDAV only. | Apple documents no structured conference field an app can read. | Detect a link in URL, location, then notes. |
| 4. "Leaves me free" marker | `EKEvent.availability`: `free`, `busy`, `tentative`, `unavailable`, `notSupported`. | `TRANSP:TRANSPARENT` / `OPAQUE`. | CalDAV only. | `notSupported` per calendar; whether iCloud calendars support it is undocumented. | Treat unknown as busy. |
| 5. Cancelled: kept or removed | `EKEvent.status == .canceled` when the event is still there. Change notification does not say what changed. | `STATUS:CANCELLED`; a deletion is a `404` in a sync report. | CalDAV only. | Apple does not document whether a cancelled invitation stays or disappears. | Handle both: a cancelled marker, and silent disappearance found by diffing. |
| 6. Events form one series | `hasRecurrenceRules`, shared `calendarItemExternalIdentifier`, `isDetached`, `occurrenceDate`, `EKSpan`. | One `UID` per series, `RRULE`, overrides with `RECURRENCE-ID`. | CalDAV only. | A "this and future" edit can split the series into two identifiers. | Key occurrences by series identifier plus original occurrence date. |
| 7. Link that opens the event | In-app `EKEventViewController` (iPhone, Mac Catalyst). Mac: scripting command `show`. **No documented URL.** | None. | None. Only `icloud.com/calendar`. | No documented deep link on any platform. | Show details in-app; open Calendar on the right day. |
| 8. Same event in two accounts | `calendarItemExternalIdentifier`, with documented duplicate cases. | iCalendar `UID`, globally unique by standard. | CalDAV only. | Apple never says the external identifier is the iCalendar UID; recurrence needs a second key. | Identifier plus occurrence date, then start, end and title. |

---

### 3. Replying to an invitation

#### 3.1 EventKit and EventKitUI

- **Documented by Apple**: participation status is read-only. [EKParticipant](https://developer.apple.com/documentation/eventkit/ekparticipant): "EventKit cannot add participants to an event nor change participant information. Use the properties in this class to get information about a participant."
- **Documented by Apple**: declaration has no setter. [participantStatus](https://developer.apple.com/documentation/eventkit/ekparticipant/participantstatus): `var participantStatus: EKParticipantStatus { get }`.
- **Documented by Apple**: the attendee list is read-only. [attendees](https://developer.apple.com/documentation/eventkit/ekcalendaritem/attendees): "This property is read-only; it is not possible to add attendees with Event Kit."
- **Documented by Apple**: readable values. [EKParticipantStatus](https://developer.apple.com/documentation/eventkit/ekparticipantstatus): `unknown`, `pending` ("The participant has yet to respond to the event."), `accepted`, `declined`, `tentative`, `delegated`, `completed`, `inProcess`.
- **Documented by Apple**: finding the person's own entry. [isCurrentUser](https://developer.apple.com/documentation/eventkit/ekparticipant/iscurrentuser): "A Boolean value indicating whether this participant represents the owner of this account."
- **Inferred**: an app reads its user's reply by finding the attendee where `isCurrentUser` is true, then reading `participantStatus`. For a recurring event it does so on each occurrence it fetched.
- **Documented by Apple**: a system view lets the person reply. [EKEventViewAction.responded](https://developer.apple.com/documentation/eventkitui/ekeventviewaction/responded): "The user responded to and saved a pending event invitation." SDK header `EKEventViewController.h`: "If the user taps a button which deletes the event, or responds to an invite, this method is called on the delegate so that the delegate can decide to dismiss the view controller."
- **Documented by Apple**: that view exists on iPhone, iPad, Mac Catalyst and visionOS. [EKEventViewController](https://developer.apple.com/documentation/eventkitui/ekeventviewcontroller): platforms "iOS 4.0; iPadOS 4.0; Mac Catalyst 13.1; visionOS 1.0".
- **Documented by Apple**: it needs full access. [Accessing Calendar using EventKit and EventKitUI](https://developer.apple.com/documentation/eventkit/accessing-calendar-using-eventkit-and-eventkitui): "In iOS 17, an app with full access can create, edit, save, delete, and fetch all events on all the user’s calendars. Additionally, the app can display events using `EKEventViewController`".
- **Unverified / undocumented**: whether that view offers "this occurrence" versus "whole series" when the person replies, and whether it lets the person change an earlier reply.
- **Documented by Apple**: Calendar scripting on Mac cannot reply either. Calendar scripting dictionary: `<property name="participation status" access="r" ... description="The invitation status for the attendee.">`.
- **Documented by Apple**: the EventKit error list names reply-related failures without any public reply method. [EKError.Code](https://developer.apple.com/documentation/eventkit/ekerror/code): `invitesCannotBeMoved` ("You can’t move the event because it’s an invitation.") and `invalidInviteReplyCalendar` ("The calendar is invalid or nil.").

#### 3.2 What Apple's own apps let the person do

- **Documented by Apple**: three answers. [Reply to invitations in Calendar on iPhone](https://support.apple.com/guide/iphone/reply-to-invitations-iphc0eddfe3c/ios): "Tap your response—Accept, Maybe, or Decline."
- **Documented by Apple**: changing a reply on Mac. [Send and receive invitations to events in Calendar on Mac](https://support.apple.com/guide/calendar/send-and-receive-invitations-to-events-icl1016/mac): "You can also change your reply in the event Info window. To do so, double-click or force click the event, click the My Status pop-up menu in the event Info window, then choose a status."
- **Documented by Apple**: changing a reply on iCloud.com. [Receive and reply to a calendar event invitation on iCloud.com](https://support.apple.com/guide/icloud/receive-and-reply-to-invitations-mm6b1a8534/icloud): "You can update your reply in the event on your calendar or in the original email invitation."
- **Documented by Apple**: invitations may never reach the calendar until the person acts. Same page: "Receive via Email: Event invitations are emailed to the address specified. You can reply to the event invitation in the email. This option is useful if your primary calendar isn’t your iCloud calendar." and "In the invitation email you received, tap or double-click the invitation to add the event to your calendar."
- **Unverified / undocumented**: Apple's guides do not describe replying to one occurrence versus the whole series.

#### 3.3 CalDAV

- **Standard only**: an attendee may change their own status. [RFC 6638 §3.2.2.1](https://www.rfc-editor.org/rfc/rfc6638.txt): "Servers MUST allow \"Attendees\" to make the following iCalendar data changes" ... "1.   change their own \"PARTSTAT\" iCalendar property parameter value."
- **Standard only**: the server sends the reply. [RFC 6638 §3.2.2.3](https://www.rfc-editor.org/rfc/rfc6638.txt): "If the \"Attendee\" changes one or more \"PARTSTAT\" iCalendar property values on any component, or adds an overridden component with a changed \"PARTSTAT\" property, then the server MUST deliver an iTIP \"REPLY\" scheduling message to the \"Organizer\" to indicate the new participation status of the \"Attendee\"."
- **Standard only**: values. [RFC 5545 §3.2.12](https://www.rfc-editor.org/rfc/rfc5545.txt): `partstat-event = ("NEEDS-ACTION" / "ACCEPTED" / "DECLINED" / "TENTATIVE" / "DELEGATED" ...)`. "Maybe" is `TENTATIVE`.
- **Standard only**: whole series is the master component; one occurrence is an overridden component. [RFC 6638 §3.2.2.1](https://www.rfc-editor.org/rfc/rfc6638.txt): "11.  add new components to represent overridden recurrence instances, provided the only changes to the recurrence instance follow the rules above." Appendix B.7 is titled "Example: \"Attendee\" Declining an Instance of a Recurring Event".
- **Standard only**: removing one occurrence counts as declining it. [RFC 6638 §3.2.2.3](https://www.rfc-editor.org/rfc/rfc6638.txt): "If the \"Attendee\" adds an \"EXDATE\" property value to effectively remove a recurrence instance, the server MUST deliver an iTIP \"REPLY\" scheduling message to the \"Organizer\" to indicate that the \"Attendee\" has declined the instance."
- **Standard only**: deleting the whole event counts as declining unless told otherwise. [RFC 6638 §8.1](https://www.rfc-editor.org/rfc/rfc6638.txt): "the server MUST send an appropriate reply scheduling message with the \"Attendee's\" \"PARTSTAT\" iCalendar property parameter value set to \"DECLINED\"".
- **Standard only**: changing a reply later is the same request again. The rule in §3.2.2.3 applies to any change of `PARTSTAT`.
- **Standard only**: a reschedule resets the reply. [RFC 6638 §3.2.8](https://www.rfc-editor.org/rfc/rfc6638.txt): "Servers MUST reset the \"PARTSTAT\" property parameter value of all \"ATTENDEE\" properties, except the one that corresponds to the \"Organizer\", to \"NEEDS-ACTION\" for each calendar component change that causes any instance to be rescheduled."
- **Standard only**: an attendee may be invited to only some occurrences. [RFC 6638 §3.2.6](https://www.rfc-editor.org/rfc/rfc6638.txt): "Servers MUST ensure that \"Attendees\" only get information about recurrence instances that explicitly include them as an \"Attendee\"".
- **Unverified / undocumented**: Apple does not state that iCloud's CalDAV service implements RFC 6638 for third-party clients, nor that a `PARTSTAT` change over CalDAV notifies the organizer.
- **Access needed**: write (a PUT on the event). Reading the current reply needs read only.

#### 3.4 Fallback

- Show the current reply. This is read-only and documented on EventKit.
- iPhone and Mac Catalyst: present `EKEventViewController` and let the system collect the reply.
- Native Mac app: reveal the event in Calendar (section 9) and let the person reply there.
- Windows: send the person to iCloud.com, Outlook or the invitation email. Apple documents replying in each of the first and third.
- CalDAV reply is possible to attempt, but nothing from Apple backs a promise.

---

### 4. Telling my calendars from shared or subscribed ones

#### 4.1 EventKit

- **Documented by Apple**: calendar type. [EKCalendarType](https://developer.apple.com/documentation/eventkit/ekcalendartype): `local` ("A local calendar."), `calDAV` ("A CalDAV or iCloud calendar."), `exchange` ("An Exchange calendar."), `subscription` ("A locally subscribed calendar."), `birthday` ("A birthday calendar.").
- **Documented by Apple**: type derives from the source and the subscribed flag. SDK header `EKCalendar.h`: "The type of the calendar as a EKCalendarType. This is actually based on what source the calendar is in, as well as whether it is a subscribed calendar."
- **Documented by Apple**: a subscription stored in an account keeps the account's type. [EKCalendar.type](https://developer.apple.com/documentation/eventkit/ekcalendar/type): "CalDAV-subscribed calendars are of type `EKCalendarType.calDAV` with `isSubscribed` set to `true`."
- **Documented by Apple**: subscribed flag. [isSubscribed](https://developer.apple.com/documentation/eventkit/ekcalendar/issubscribed): "A Boolean value indicating whether the calendar is a subscribed calendar."
- **Documented by Apple**: content can be modified or not. [allowsContentModifications](https://developer.apple.com/documentation/eventkit/ekcalendar/allowscontentmodifications): "A Boolean value that indicates whether you can add, edit, and delete items in the calendar."
- **Documented by Apple**: immutability is about the calendar itself, not its events. [isImmutable](https://developer.apple.com/documentation/eventkit/ekcalendar/isimmutable): "If `true`, the calendar is immutable; otherwise it is not. Events and reminders can still be added to an immutable calendar."
- **Documented by Apple**: source type. [EKSourceType](https://developer.apple.com/documentation/eventkit/eksourcetype): `local`, `exchange`, `calDAV`, `mobileMe`, `subscribed` ("Represents a subscribed source."), `birthdays` ("Represents a birthday source.").
- **Documented by Apple**: delegated account flag. SDK header `EKSource.h`: "Returns YES if this EKSource represents an account delegated by another user." The web page for [isDelegate](https://developer.apple.com/documentation/eventkit/eksource/isdelegate) has no description.
- **Inferred**: **no public property says that a calendar is shared with the person by someone else.** The full public property list of `EKCalendar` (web page and SDK header) is: `source`, `calendarIdentifier`, `title`, `type`, `allowsContentModifications`, `isSubscribed`, `isImmutable`, `cgColor`/`color`, `supportedEventAvailabilities`, `allowedEntityTypes`. None names an owner or a sharing state.
- **Inferred**: a calendar shared with the person in read-only mode shows `allowsContentModifications == false`. One shared in read-write mode is indistinguishable from the person's own calendar.
- **Documented by Apple**: built-in Birthdays. [birthdayContactIdentifier](https://developer.apple.com/documentation/eventkit/ekevent/birthdaycontactidentifier): "This property only applies to events in the built-in Birthdays calendar." [Show holidays and birthdays in Calendar on Mac](https://support.apple.com/guide/calendar/show-holidays-and-birthdays-iclead4e0ec3/mac): "The Birthdays calendar displays birthdays it finds in the Contacts app."
- **Documented by Apple**: Holidays is a subscription. [Use the Holidays calendar on iPhone](https://support.apple.com/guide/iphone/use-the-holidays-calendar-iph80d93ac49/ios): "The Holidays calendar is a subscription calendar. You can’t add or delete holidays, because subscription calendars can be modified only by the calendar provider."
- **Inferred**: Holidays therefore reports `isSubscribed == true`. Which `type` it reports is undocumented.
- **Documented by Apple**: Apple's own UI does know the sharer. [Share calendars on Mac](https://support.apple.com/guide/calendar/share-calendars-icl32362/mac): "If you see a Shared By [name] list instead of a Shared With list, only the person named can add people." That information is not in the public EventKit API.

#### 4.2 CalDAV

- **Standard only** (Apple-authored spec): shared calendars carry extra resource types. [Shared and Published Calendars in CalDAV §5.2.1](https://github.com/apple/ccs-calendarserver/blob/master/doc/Extensions/caldav-sharing.txt): "CS:shared-owner (Section 6.1): used to indicate that the calendar is owned by the current user and is being shared by them." and "CS:shared (Section 6.2): used to indicate that the calendar is owned by another user and is being shared to the current user."
- **Standard only**: the sharer is named. Same spec §5.2.2: "servers SHOULD include a CS:organizer XML element on calendar collection resources of the sharees to provide clients with a fast way to determine who the sharer is." §5.5.5: "The DAV:owner WebDAV property MUST be present on a shared calendar and MUST provide a reference to a principal-URL of the sharer (owner) of the shared calendar."
- **Standard only**: access level. Same spec §5.5.1: "CS:read  When present this indicates that sharees can read calendar data but cannot change it." and "CS:read-write  When present this indicates that sharees can read and write calendar data."
- **Standard only**: effective privileges. [RFC 3744 §5.4](https://www.rfc-editor.org/rfc/rfc3744.txt): "DAV:current-user-privilege-set is a protected property containing the exact set of privileges (as computed by the server) granted to the currently authenticated HTTP user."
- **Standard only**: feature discovery. Sharing spec §5.1: "A server that supports the features described in this document MUST include \"calendarserver-sharing\" as a field in the DAV response header from an OPTIONS request on any resource that supports these features."
- **Unverified / undocumented**: subscribed calendars. No Apple-published extension spec for subscribed calendars was found. The `doc/Extensions` folder of Apple's Calendar Server holds specs for ctag, notifications, private comments, private events, proxy, pubsub discovery, recurrence split, scheduling changes, sharing, bulk change and masked UIDs, but none for subscriptions. The server source only declares the element: [twistedcaldav/customxml.py](https://github.com/apple/ccs-calendarserver/blob/master/twistedcaldav/customxml.py) has `name = "subscribed"` with the docstring "Denotes a subscribed calendar collection."
- **Unverified / undocumented**: whether iCloud returns `CS:shared`, `CS:shared-owner`, `CS:invite` or `CS:subscribed` to a third-party client.
- **Inferred**: Birthdays is built from Contacts on the device, so it is not an iCloud CalDAV calendar and will not appear over CalDAV.

#### 4.3 Fallback

- Classify with what is documented: Birthdays (`type == .birthday`), subscribed (`isSubscribed`), read-only (`!allowsContentModifications`), delegated account (`source.isDelegate`).
- For read-write calendars, ask the person which ones are theirs. Nothing public answers that on EventKit.
- For a per-event signal, see whether the organizer is the current user (`EKEvent.organizer`, `isCurrentUser`). This describes the event, not the calendar.

---

### 5. A video-call link designated by the calendar

#### 5.1 EventKit

- **Inferred**: no structured conference field is readable. The public properties of `EKEvent` and `EKCalendarItem` (web pages and SDK headers) contain no conference or video-call property. A search of `EKEvent.h` and `EKCalendarItem.h` in the Xcode 27.1 SDK for "conferenc" and "virtual" returns nothing.
- **Documented by Apple**: the virtual-conference API is for providers, not readers. [EKVirtualConferenceProvider](https://developer.apple.com/documentation/eventkit/ekvirtualconferenceprovider): "`EKVirtualConferenceProvider` lets apps that offer virtual conferencing services to integrate directly with events in users’ calendars. To add this support to your app, add a virtual conference extension."
- **Documented by Apple**: the system calls the extension, not the reverse. Same page: "EventKit calls `fetchVirtualConference(identifier:completionHandler:)` on your virtual conference provider to retrieve an instance of `EKVirtualConferenceDescriptor`."
- **Inferred**: an app cannot use this API to read the conference of an existing event. `EKVirtualConferenceDescriptor` is created by the provider and handed to the system; no API returns one for an event.
- **Documented by Apple**: event URL. [EKCalendarItem.url](https://developer.apple.com/documentation/eventkit/ekcalendaritem/url): "The URL for the calendar item." Declared `var url: URL? { get set }`.
- **Documented by Apple**: location text. [location](https://developer.apple.com/documentation/eventkit/ekcalendaritem/location): "The location associated with the calendar item."
- **Documented by Apple**: structured location is a place, not a call. [structuredLocation](https://developer.apple.com/documentation/eventkit/ekevent/structuredlocation): "The event’s location with a potential geocoordinate." [EKStructuredLocation](https://developer.apple.com/documentation/eventkit/ekstructuredlocation) exposes only `title`, `geoLocation` and `radius`. SDK header `EKEvent.h`: "The getter for EKEvent’s location property just returns the structured location’s title."
- **Documented by Apple**: notes. [notes](https://developer.apple.com/documentation/eventkit/ekcalendaritem/notes): "The notes associated with the calendar item."
- **Documented by Apple**: Calendar puts video links in the location field. [Create and edit events in Calendar on iPhone](https://support.apple.com/guide/iphone/create-and-edit-events-in-calendar-iph3d110f84/ios): "Tap Location or Video Call, then enter a physical location or tap FaceTime to enter a video link for a remote event." and "You can also copy a FaceTime link you created or received and paste it in the Location field."
- **Documented by Apple**: Calendar has its own join action. [Manage notifications in Calendar on Mac](https://support.apple.com/guide/calendar/manage-notifications-icl624fd1912/mac): "Join an online meeting: Click Options, then choose Join."
- **Unverified / undocumented**: how Calendar decides that an event has a joinable call, and where it stores a provider's conference so that EventKit could return it.

#### 5.2 CalDAV

- **Standard only**: structured conference property. [RFC 7986 §5.11](https://www.rfc-editor.org/rfc/rfc7986.txt): "Purpose:  This property specifies information for accessing a conferencing system." and "This property can be specified multiple times in a \"VEVENT\" or \"VTODO\" calendar component."
- **Standard only**: the event URL is not a join link by definition. [RFC 5545 §3.8.4.6](https://www.rfc-editor.org/rfc/rfc5545.txt): "This property may be used in a calendar component to convey a location where a more dynamic rendition of the calendar information associated with the calendar component can be found."
- **Standard only**: location. [RFC 5545 §3.8.1.7](https://www.rfc-editor.org/rfc/rfc5545.txt): "This property defines the intended venue for the activity defined by a calendar component."
- **Standard only**: structured location component. [RFC 9073 §7.2](https://www.rfc-editor.org/rfc/rfc9073.txt): "This component provides rich information about the location of an event using the structured data property or, optionally, a plain-text typed value."
- **Unverified / undocumented**: whether iCloud stores or returns `CONFERENCE`, and which properties Apple's Calendar writes for a FaceTime or third-party call. Apple-specific `X-` properties are not publicly specified.

#### 5.3 Fallback

- Look for a link in this order: event URL, location, notes. Recognise known call providers by URL pattern.
- Describe it as a link found in the event text, not as a link designated by the calendar. Nothing from Apple supports the second wording.
- Access needed: read.

---

### 6. The marker saying an event leaves me free

#### 6.1 EventKit

- **Documented by Apple**: [EKEvent.availability](https://developer.apple.com/documentation/eventkit/ekevent/availability): "This setting is used by CalDAV and Exchange servers to indicate how the event should be treated for scheduling purposes." Declared `var availability: EKEventAvailability { get set }`.
- **Documented by Apple**: values. [EKEventAvailability](https://developer.apple.com/documentation/eventkit/ekeventavailability): `notSupported` ("Availability settings are not supported by the event’s calendar."), `busy`, `free`, `tentative`, `unavailable`. SDK header `EKEvent.h`: `EKEventAvailabilityNotSupported = -1, EKEventAvailabilityBusy = 0`.
- **Documented by Apple**: the "not supported" case. Same property page: "If the event’s calendar does not support availability settings, this property’s value is `EKEventAvailability.notSupported`."
- **Documented by Apple**: per-calendar support. [supportedEventAvailabilities](https://developer.apple.com/documentation/eventkit/ekcalendar/supportedeventavailabilities): "If the calendar doesn’t support event availability settings, this value is `EKCalendarEventAvailabilityNone`." The mask has `busy`, `free`, `tentative`, `unavailable`.
- **Unverified / undocumented**: which of these values iCloud calendars support, and which value subscribed, Birthdays and Holidays calendars report.
- **Access needed**: read to see it; write to set it.

#### 6.2 CalDAV

- **Standard only**: [RFC 5545 §3.8.2.7](https://www.rfc-editor.org/rfc/rfc5545.txt): "This property defines whether or not an event is transparent to busy time searches." Values `"OPAQUE"` and `"TRANSPARENT"`, with ";Default value is OPAQUE".
- **Standard only**: only two states exist. EventKit's `tentative` and `unavailable` have no `TRANSP` counterpart.
- **Standard only**: an attendee may set it on their own copy. [RFC 6638 §3.2.2.1](https://www.rfc-editor.org/rfc/rfc6638.txt): "2.   add, modify, or remove any \"TRANSP\" iCalendar properties."
- **Standard only** (Apple-authored spec): in a shared calendar it is per person. [Sharing spec §5.5.4](https://github.com/apple/ccs-calendarserver/blob/master/doc/Extensions/caldav-sharing.txt): "the server MUST treat the following iCalendar data objects as per-user:", followed by the two list items "TRANSP property" and "VALARM component".
- **Standard only**: a whole calendar can be transparent. [RFC 6638 §9.1](https://www.rfc-editor.org/rfc/rfc6638.txt): "When the CALDAV:transparent XML element is used, the calendar object resources in the corresponding calendar collection MUST NOT contribute to busy time." Sharing spec §5.5.5: "when a shared calendar is first accepted by a sharee, the server SHOULD set the CALDAV:schedule-calendar-transp property to the value CALDAV:transparent".
- **Unverified / undocumented**: that iCloud does any of this.

#### 6.3 Fallback

- `free` or `TRANSPARENT` means free. A missing property over CalDAV means busy, by the standard's default.
- `notSupported` means unknown. Treat as busy, or let the person choose per calendar.

---

### 7. Cancelled: kept and marked, or removed

#### 7.1 EventKit

- **Documented by Apple**: status values. [EKEventStatus](https://developer.apple.com/documentation/eventkit/ekeventstatus): `none` ("The event has no status."), `confirmed`, `tentative`, `canceled` ("The event is canceled.").
- **Documented by Apple**: only "canceled" is reliable. [EKEvent.status](https://developer.apple.com/documentation/eventkit/ekevent/status): "You should act based on an event’s status only if the status is `EKEventStatus.canceled`, which indicates that the event has been canceled. Other statuses should be considered informational."
- **Documented by Apple**: read-only. SDK header `EKEvent.h`: "You cannot set this property. If you wish to cancel an event, you should simply remove it using removeEvent:."
- **Documented by Apple**: the change signal carries no detail. [EKEventStoreChanged](https://developer.apple.com/documentation/foundation/nsnotification/name-swift.struct/ekeventstorechanged): "This notification is posted whenever changes are made to the Calendar database, including adding, removing, and changing events or reminders. Individual changes are not described. When you receive this notification, you should refetch all `EKEvent` and `EKReminder` objects you have accessed, as they are considered stale."
- **Documented by Apple**: the newer message type is the same signal. [EKEventStore.EventStoreChanged](https://developer.apple.com/documentation/eventkit/ekeventstore/eventstorechanged) (iOS 26, macOS 26): "A notification posted when changes are made to the Calendar or Reminders database." The Swift interface in the SDK declares only `init()`, with no payload.
- **Documented by Apple**: detecting a deletion. [refresh()](https://developer.apple.com/documentation/eventkit/ekevent/refresh()): "If this method returns `false`, the event has been deleted or otherwise invalidated, and you should not continue to use it." SDK header `EKEvent.h`: "If eventWithIdentifier: returns nil, the event was deleted."
- **Documented by Apple**: the identifier is not stable enough to rely on alone. [eventIdentifier](https://developer.apple.com/documentation/eventkit/ekevent/eventidentifier): "If the calendar of an event changes, its identifier most likely changes as well." SDK header: "It is currently also possible for the ID to change due to a sync operation."
- **Documented by Apple**: declined events exist as a separate display state. [Reply to invitations in Calendar on iPhone](https://support.apple.com/guide/iphone/reply-to-invitations-iphc0eddfe3c/ios): "To see events you declined, tap , then turn on Show Declined Events." [Symbols used in Calendar on Mac](https://support.apple.com/guide/calendar/symbols-used-in-calendar-symbls/mac): "To see events you declined, choose View > Show Declined Events."
- **Unverified / undocumented**: whether EventKit returns declined events to an app by default.

#### 7.2 What Apple documents about cancellation

- **Documented by Apple**: the organizer side. [Delete or hide a calendar event on iCloud.com](https://support.apple.com/guide/icloud/delete-or-hide-an-event-mmfbbb4470/icloud): "If you invited anyone to the event or if it belongs to a shared calendar, participants are notified of the cancellation."
- **Documented by Apple**: an invitee removes an invitation by declining. Same page: "Delete an event you’re invited to: Tap or double-click the event to select it, then decline the event."
- **Unverified / undocumented**: the attendee side. No Apple page read says whether a cancelled invitation disappears from the attendee's iCloud calendar or stays with a cancelled marker, nor whether a notification remains. The Mac, iPhone and iCloud.com guide pages for invitations, events and notifications contain no statement on it.
- **Inferred**: `EKEventStatus.canceled` exists, so some calendars do keep cancelled events. Nothing says iCloud is one of them.

#### 7.3 CalDAV

- **Standard only**: status values. [RFC 5545 §3.8.1.11](https://www.rfc-editor.org/rfc/rfc5545.txt): `"TENTATIVE"    ;Indicates event is tentative.`, `"CONFIRMED"    ;Indicates event is definite.`, `"CANCELLED"    ;Indicates event was cancelled.`
- **Standard only**: the organizer's deletion becomes a cancel message. [RFC 6638 §3.2.1.3](https://www.rfc-editor.org/rfc/rfc6638.txt): "When an \"Organizer\" removes a scheduling object resource, the server MUST inspect each \"ATTENDEE\" property to determine whether to send a scheduling message." The table gives `CANCEL` for the default agent.
- **Standard only**: the cancel message marks the event cancelled. [RFC 5546 §3.2.5](https://www.rfc-editor.org/rfc/rfc5546.txt), row `STATUS`: "MUST be set to CANCELLED to cancel the entire event.  If uninviting specific Attendees, then MUST NOT be included."
- **Standard only**: one occurrence or the whole series. Same section: "To cancel the complete range of a recurring event, the \"UID\" property value for the event MUST be specified and a \"RECURRENCE-ID\" MUST NOT be specified in the \"CANCEL\" method.  In order to cancel an individual instance of the event, the \"RECURRENCE-ID\" property value for the event MUST be specified in the \"CANCEL\" method."
- **Standard only**: the server updates the attendee's copy; the standard does not say "keep" or "remove". [RFC 6638 §4](https://www.rfc-editor.org/rfc/rfc6638.txt): "Servers MUST automatically process incoming scheduling messages using the rules defined by [RFC5546], by creating or updating the corresponding scheduling object resources on calendars owned by the owner of the scheduling Inbox collection." §4.1: "the server processes the scheduling message and updates the matching scheduling object resource belonging to the \"Attendee\" to reflect the changes sent by the \"Organizer\"."
- **Standard only**: a trace stays in the scheduling inbox. Same §4: "the scheduling message is stored in the scheduling Inbox collection as an indicator to the client that a scheduling operation has taken place."
- **Standard only** (Apple-authored spec): the inbox item can say "cancel". [Change Indicators for Processed CalDAV Scheduling Messages](https://github.com/apple/ccs-calendarserver/blob/master/doc/Extensions/caldav-schedulingchanges.txt): `<!ELEMENT action (create|update|cancel|reply)>` and `<!-- Calendar object was cancelled -->`.
- **Standard only**: how a removal looks to a syncing client. [RFC 6578 §3.2](https://www.rfc-editor.org/rfc/rfc6578.txt): "For members that have been removed, the DAV:response MUST contain one DAV:status with a value set to '404 Not Found' and MUST NOT contain any DAV:propstat element."
- **Standard only** (Apple-authored spec): the older polling signal. [CalDAV CTag](https://github.com/apple/ccs-calendarserver/blob/master/doc/Extensions/caldav-ctag.txt): "When the calendar collection changes, the CTag value changes."
- **Inferred**: a sync report says that a resource is gone, not why. A cancellation that removes the event and a plain deletion look identical.
- **Unverified / undocumented**: which of these iCloud implements, including sync reports, ctag and the scheduling inbox.

#### 7.4 Fallback

- Support both outcomes. If the event is still returned with a cancelled status, show it as cancelled.
- If the event simply stops being returned, the app only knows by comparing with what it stored. It cannot tell "cancelled" from "deleted" or "moved".
- Access needed: read.

---

### 8. Whether the service states that events form one series

#### 8.1 EventKit

- **Documented by Apple**: EventKit hands out occurrences. SDK header `EKEvent.h`: "The EKEvent class represents an occurrence of an event."
- **Documented by Apple**: recurrence flag and rule. [hasRecurrenceRules](https://developer.apple.com/documentation/eventkit/ekcalendaritem/hasrecurrencerules): "A Boolean value that indicates whether the calendar item has recurrence rules." and "The implementation only supports a single recurrence rule. Adding a recurrence rule replaces the single recurrence rule."
- **Documented by Apple**: all occurrences share one identifier. [calendarItemExternalIdentifier](https://developer.apple.com/documentation/eventkit/ekcalendaritem/calendaritemexternalidentifier): "Recurring event identifiers are the same for all occurrences. If you wish to differentiate between occurrences, you may want to use the start date."
- **Documented by Apple**: lookups return the first occurrence. [event(withIdentifier:)](https://developer.apple.com/documentation/eventkit/ekeventstore/event(withidentifier:)): "Locates the first occurrence of an event with a given identifier."
- **Documented by Apple**: modified occurrence. [isDetached](https://developer.apple.com/documentation/eventkit/ekevent/isdetached): "This value is `true` if and only if the event is part of a repeating event and one or more of its attributes have been modified from the repeating event’s default attributes."
- **Documented by Apple**: pointing back to the original slot. [occurrenceDate](https://developer.apple.com/documentation/eventkit/ekevent/occurrencedate): "The original occurrence date of an event if it is part of a recurring series." and "This value remains the same even when the event has been detached and its start date has changed."
- **Documented by Apple**: edit scope. [EKSpan](https://developer.apple.com/documentation/eventkit/ekspan): `thisEvent` ("Modifications to this event instance should affect only this instance.") and `futureEvents` ("Modifications to this event instance should also affect future instances of this event.").
- **Inferred**: there is no "all events" span. Changing the whole series means applying `futureEvents` to the first occurrence.
- **Unverified / undocumented**: what happens to identifiers after a `futureEvents` save in the middle of a series. EventKit does not say whether the later part keeps the same external identifier.

#### 8.2 CalDAV

- **Standard only**: one identifier for the series. [RFC 5545 §3.8.4.7](https://www.rfc-editor.org/rfc/rfc5545.txt): "The full range of calendar components specified by a recurrence set is referenced by referring to just the \"UID\" property value corresponding to the calendar component.  The \"RECURRENCE-ID\" property allows the reference to an individual instance within the recurrence set."
- **Standard only**: how a modified occurrence points back. [RFC 5545 §3.8.4.4](https://www.rfc-editor.org/rfc/rfc5545.txt): "The property value is the original value of the \"DTSTART\" property of the recurrence instance." and "if the intent is to change a Friday meeting to Thursday, the DATE-TIME is still set to the original Friday meeting."
- **Standard only**: the series and its overrides live in one resource. [RFC 4791 §4.1](https://www.rfc-editor.org/rfc/rfc4791.txt): "Calendar components with the same UID property value, in a given calendar collection, MUST be contained in the same calendar object resource.  This ensures that all components in a recurrence \"set\" are contained in the same calendar object resource."
- **Standard only**: a resource may hold overrides without the master. Same section: "It is possible for a calendar object resource to just contain components that represent \"overridden\" instances ... without also including the \"master\" recurring component".
- **Standard only**: "this and future" in the standard. [RFC 5545 §3.8.4.4](https://www.rfc-editor.org/rfc/rfc5545.txt): "The value for the range parameter can only be \"THISANDFUTURE\" to indicate a range defined by the given recurrence instance and all subsequent instances."
- **Standard only**: the standard itself allows a split. Same section: "the calendar application could simply truncate the unbounded recurring calendar component (i.e., with the \"COUNT\" or \"UNTIL\" rule parts), and create two new unbounded recurring calendar components for the future instances."
- **Standard only** (Apple-authored spec): in practice clients split, and the link is lost. [Smart Splitting of Recurring Events in CalDAV](https://github.com/apple/ccs-calendarserver/blob/master/doc/Extensions/caldav-recursplit.txt): "However, the \"RANGE\" behavior is not always implemented. Instead, clients split the recurring series into two separate events (different UIDs and thus different calendar object resources stored in a CalDAV calendar)."
- **Standard only** (Apple-authored spec): the reply is lost with it. Same spec: "the \"PARTSTAT\" parameter on the \"ATTENDEE\" properties in the new calendar object resource will be forcibly reset to \"NEEDS-ACTION\", requiring attendees to re-accept/decline the ongoing recurrence series".
- **Standard only** (Apple-authored spec): Apple's server extension keeps a link between the two halves. Same spec: "The server MUST add a \"RELATED-TO\" property, with a \"RELTYPE\" parameter set to \"X-CALENDARSERVER-RECURRENCE-SET\", to all components of the existing and new resources, if one does not already exist."
- **Unverified / undocumented**: whether iCloud implements that extension, and whether Apple's Calendar splits a series on "this and future" edits against iCloud.

#### 8.3 Fallback

- Key an occurrence by series identifier plus original occurrence date (`occurrenceDate`, or `RECURRENCE-ID`). Do not key it by start date, which moves when an occurrence is rescheduled.
- Expect a series to become two after a "this and future" edit. Where a `RELATED-TO` link is present over CalDAV, use it. Otherwise the two halves are separate series as far as any documented signal goes.
- Access needed: read.

---

### 9. A link that opens the event in the calendar

#### 9.1 iPhone

- **Documented by Apple**: the documented way is an in-app system view. [EKEventViewController](https://developer.apple.com/documentation/eventkitui/ekeventviewcontroller): "The event view controller’s primary purpose is to present to the user a modal display containing the details of a calendar event."
- **Documented by Apple**: no Calendar URL scheme is published. [Apple URL Scheme Reference](https://developer.apple.com/library/archive/featuredarticles/iPhoneURLScheme_Reference/Introduction/Introduction.html) (updated 2017-09-19) covers Mail, Phone, FaceTime, SMS, Maps, iTunes and YouTube links only, and adds: "As a result, this document does not describe all URL schemes supported on different Apple platforms."
- **Unverified / undocumented**: `calshow:` and `x-apple-calevent:`. A search limited to developer.apple.com and support.apple.com returns these only in forum threads, never in documentation. No documented scheme opens a specific event.
- **Inferred**: Apple's App Review may treat reliance on an undocumented scheme as fragile. The spec should not promise it.

#### 9.2 Mac

- **Documented by Apple**: no native EventKitUI (section 1.3). A Mac Catalyst app can use `EKEventViewController` (Mac Catalyst 13.1).
- **Documented by Apple**: Calendar can be scripted to show one event. Calendar scripting dictionary: `<command name="show" ... description="Show the event or to-do in the calendar window">`. [Calendar Scripting Guide: Revealing an Event](https://developer.apple.com/library/archive/documentation/AppleApplications/Conceptual/CalendarScriptingGuide/Calendar-RevealanEvent.html) (archived, updated 2016-09-13): "Use the show command to bring Calendar to the front and show a specified event".
- **Documented by Apple**: the event is found by its identifier. [Calendar Scripting Guide: Locating an Event](https://developer.apple.com/library/archive/documentation/AppleApplications/Conceptual/CalendarScriptingGuide/Calendar-LocateanEvent.html): "The most accurate way is to match an event to a unique identifier." Dictionary: `<property name="uid" ... access="r" type="text" description="An unique event key.">`.
- **Documented by Apple**: opening a day instead of an event. Dictionary: `<command name="view calendar" ... description="Show calendar on the given date">`.
- **Documented by Apple**: it needs the person's Automation consent. [NSAppleEventsUsageDescription](https://developer.apple.com/documentation/bundleresources/information-property-list/nsappleeventsusagedescription): "This key is required if your app uses APIs that send Apple events." [Apple Events Entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.automation.apple-events): "A Boolean value that indicates whether the app may prompt the user for permission to send Apple events to other apps."
- **Unverified / undocumented**: whether the scripting `uid` equals EventKit's `calendarItemExternalIdentifier` or the iCalendar `UID`; how `show` behaves for one occurrence of a series; whether a sandboxed Mac App Store app may send these events to Calendar. The dictionary declares access groups `com.apple.iCal.read`, `com.apple.iCal.read-write` and `com.apple.iCal.UI`, but the entitlement page for scripting targets returned 404 and was not read.
- **Documented by Apple**: the scripting dictionary has a URL entry point, for subscribing only. Dictionary: `<command name="GetURL" ... description="Subscribe to a remote calendar through a webcal or http URL">`.

#### 9.3 iCloud.com

- **Documented by Apple**: only the app-level address appears. [Receive and reply to a calendar event invitation on iCloud.com](https://support.apple.com/guide/icloud/receive-and-reply-to-invitations-mm6b1a8534/icloud): "Go to icloud.com/calendar, then sign in to your Apple Account (if necessary)."
- **Unverified / undocumented**: a per-event address on iCloud.com. None is documented.

#### 9.4 Windows PC

- **Inferred**: nothing opens a specific iCloud event. The only documented destination is `icloud.com/calendar` in a browser. With iCloud for Windows, the event also lives in classic Outlook, which Apple does not document as a link target.

#### 9.5 Fallback

- iPhone: show the event with `EKEventViewController` inside the app.
- Mac: reveal the event through scripting where the person allowed Automation; otherwise open Calendar on the event's day; otherwise show details in-app.
- Windows: show details in-app and offer `icloud.com/calendar`.
- Over CalDAV there is no link of any kind. The CalDAV resource address is not a page a person can open.

---

### 10. Recognising the same event received through two accounts

#### 10.1 Standards

- **Standard only**: globally unique identifier. [RFC 5545 §3.8.4.7](https://www.rfc-editor.org/rfc/rfc5545.txt): "This property defines the persistent, globally unique identifier for the calendar component." and "The \"UID\" itself MUST be a globally unique identifier.  The generator of the identifier MUST guarantee that the identifier is unique."
- **Standard only**: it is how invitations, replies and cancellations are matched. Same section: "This property is an important method for group-scheduling applications to match requests with later replies, modifications, or deletion requests."
- **Standard only**: every attendee's copy carries the organizer's identifier. [RFC 5546 §3.2.5](https://www.rfc-editor.org/rfc/rfc5546.txt), row `UID` of the cancel table: "MUST be the UID of the original REQUEST." The reply table (§3.2.3) has the same row.
- **Standard only**: uniqueness is enforced per calendar, not per account. [RFC 4791 §4.1](https://www.rfc-editor.org/rfc/rfc4791.txt): "The UID property value of the calendar components contained in a calendar object resource MUST be unique in the scope of the calendar collection in which they are stored."
- **Standard only**: one account may still hold two copies. [RFC 6638 §3.2.4.1](https://www.rfc-editor.org/rfc/rfc6638.txt): "Servers MAY reject requests to create a scheduling object resource with an iCalendar \"UID\" property value already in use by another scheduling object resource owned by the same user in other calendar collections." This is a "MAY", not a guarantee.
- **Standard only** (Apple-authored spec): sharing creates duplicates. [Sharing spec §5.5.5](https://github.com/apple/ccs-calendarserver/blob/master/doc/Extensions/caldav-sharing.txt): "A scheduled iCalendar component could appear in more than one calendar collection within a sharee's calendar home if the sharee is an Attendee and the Organizer or other Attendees have shared a calendar with the sharee that includes their copies of the iCalendar component."
- **Standard only**: current guidance on the form. [RFC 7986 §5.3](https://www.rfc-editor.org/rfc/rfc7986.txt): "It is RECOMMENDED that calendar user agents now generate \"UID\" values that are hex-encoded random Universally Unique Identifier (UUID) values".
- **Inferred**: the standards guarantee that one event keeps one `UID` across attendees when every system follows them. They do not guarantee that a gateway between two calendar systems preserves it, and they do not cover copies or imports made by hand.

#### 10.2 EventKit

- **Documented by Apple**: the cross-device identifier. [calendarItemExternalIdentifier](https://developer.apple.com/documentation/eventkit/ekcalendaritem/calendaritemexternalidentifier): "The calendar item’s external identifier as provided by the calendar server." and "This identifier allows you to access the same event or reminder across multiple devices."
- **Documented by Apple**: it is not unique. Same page: "There are some cases where duplicate copies of a calendar item can exist in the same database:" followed by "A calendar item was imported from an ICS file into multiple calendars", "An event was created in a calendar shared with the user and the user was also invited to the event", "The user is a delegate of a calendar that also has this event", "A subscribed calendar was added to multiple accounts".
- **Documented by Apple**: Apple's advice. Same page: "In such cases, you should choose between calendar items based on other factors, such as the calendar or source."
- **Documented by Apple**: lookups return several items. [calendarItems(withExternalIdentifier:)](https://developer.apple.com/documentation/eventkit/ekeventstore/calendaritems(withexternalidentifier:)): "There may be more than one matching calendar item due to reasons discussed in `calendarItemExternalIdentifier`."
- **Documented by Apple**: Exchange breaks cross-platform matching. Same property page: "For Exchange servers, the identifier is different between iOS and macOS and different between devices for reminders."
- **Documented by Apple**: local and Birthdays calendars have no server identifier. SDK header `EKCalendarItem.h`: "For calendars stored locally on the device, including the birthday calendar, it simply passes through to calendarItemIdentifier."
- **Documented by Apple**: the other identifiers are local and unstable. [calendarItemIdentifier](https://developer.apple.com/documentation/eventkit/ekcalendaritem/calendaritemidentifier): "A full sync with the calendar will lose this identifier."
- **Unverified / undocumented**: Apple never states that `calendarItemExternalIdentifier` equals the iCalendar `UID`. It says only "as provided by the calendar server". Matching an EventKit event against the same event fetched over CalDAV or from another provider's API rests on that unstated equality.
- **Inferred**: the documented duplicate cases are exactly this product's situation. The same meeting seen as an invitation in one account and through a shared calendar in another will carry the same external identifier, and Apple tells the app to disambiguate by calendar or source.

#### 10.3 Recurring events

- **Documented by Apple**: one identifier for the whole series. [calendarItemExternalIdentifier](https://developer.apple.com/documentation/eventkit/ekcalendaritem/calendaritemexternalidentifier): "Recurring event identifiers are the same for all occurrences. If you wish to differentiate between occurrences, you may want to use the start date."
- **Inferred**: the start date is the wrong second key for a moved occurrence. `occurrenceDate` is documented as stable ("This value remains the same even when the event has been detached and its start date has changed"), and it corresponds to `RECURRENCE-ID` on the CalDAV side.
- **Standard only**: two accounts may hold different parts of one series. [RFC 6638 §3.2.6](https://www.rfc-editor.org/rfc/rfc6638.txt): "if an \"Attendee\" is invited to only a single instance of a recurring event ... Any scheduling messages delivered to the \"Attendee\" will only contain information about this overridden instance."
- **Standard only** (Apple-authored spec): a split series has two identifiers (section 8.2), so matching by identifier fails across the split.

#### 10.4 Fallback

- First key: identifier (`UID` over CalDAV, `calendarItemExternalIdentifier` on EventKit) plus original occurrence date.
- Second key when identifiers differ or are missing: same start, same end, same title, same organizer.
- Keep both copies' origins. The person's reply and free/busy marker may differ between two accounts for the same event.

---

### 11. Open points

Not confirmed from any primary source:

1. **iCloud's CalDAV service is undocumented.** Apple states that iCloud calendars "are built on industry standards (CalDAV and CardDAV)" and that third-party apps can sign in with app-specific passwords. Apple publishes no server address, no discovery method, no feature list and no rate limits. Every "Standard only" claim above is untested against iCloud.
2. **Delegated authorization for third-party apps.** Apple Support documents it for "supported third-party apps" (article 121539, October 2025). The developer-side page (`developer.apple.com/contact/request/icloud-oauth2/`) redirects to sign-in and was not read. Eligibility, scopes, a read-only scope and the protocol are unknown.
3. **Scope of an app-specific password.** No Apple page says whether it can be limited to calendars or to read-only. No page read says whether it works for managed or child accounts.
4. **Replying over CalDAV on iCloud.** Whether a third-party `PARTSTAT` change is accepted and forwarded to the organizer, including organizers outside iCloud.
5. **Per-occurrence replies in Apple's UI.** Neither `EKEventViewController` documentation nor the user guides say whether a person can answer one occurrence separately from the series.
6. **Attendee side of a cancellation on iCloud.** Kept with a cancelled status, or removed? Is a notification left? Not documented.
7. **Declined events in EventKit.** Whether they are returned to an app by default.
8. **Shared-with-me in EventKit.** No public property. Whether `allowsContentModifications` is the only observable difference was not confirmed by a statement, only by the property list.
9. **Subscribed-calendar extension spec.** Not found among Apple's published extension specs; only a one-line docstring in the server source.
10. **Type reported for Holidays** and other built-in subscriptions in EventKit.
11. **Conference data.** Where Calendar stores a FaceTime or provider call, whether EventKit's `url` or `location` returns it, and whether iCloud serves `CONFERENCE`.
12. **Availability on iCloud calendars.** Which `supportedEventAvailabilities` iCloud calendars report.
13. **Identifiers after a "this and future" edit**, in EventKit and on iCloud.
14. **`calendarItemExternalIdentifier` versus iCalendar `UID`.** Equality is not stated by Apple.
15. **Calendar scripting from a sandboxed app**, the meaning of the dictionary's access groups, and whether the scripting `uid` matches EventKit's identifiers. The entitlement page for scripting targets returned 404.
16. **Public calendar feed contents** and refresh behaviour.
17. **Undocumented URL schemes** (`calshow:`, `x-apple-calevent:`): present only in forums.
18. **Reading iCloud calendars from Outlook on Windows** through Microsoft interfaces: outside Apple's documentation.
19. **Mac "show as free/busy" control**: not found in the Calendar User Guide pages read.

Pages that could not be fetched:

- `https://developer.apple.com/contact/request/icloud-oauth2/` (redirects to Apple sign-in).
- `https://developer.apple.com/forums/thread/825772` (human verification; also a forum, so not admissible).
- `https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.scripting-targets` (404).
- `https://support.apple.com/guide/calendar/publish-or-unpublish-calendars-icl1017/mac` and `.../reply-to-event-or-calendar-invitations-icl1019/mac` (both redirect to the guide's welcome page; their content now lives in "Share calendars on Mac" and "Send and receive invitations to events in Calendar on Mac").

### 12. Where the documentation contradicted the leads

- **Read access alone does not exist on EventKit.** Reading requires "full access", which is read and write. Apple says so in one sentence.
- **An OAuth-style route does exist**, but only for "supported third-party apps". The lead assumed app-specific passwords were the only route.
- **EventKitUI is not available to native Mac apps.** Only Mac Catalyst.
- **`EKVirtualConferenceProvider` cannot read anything.** It is an extension point through which a calling app supplies rooms and links.
- **`EKStructuredLocation` is not a conference container.** Apple's page describes it as "A class that specifies a geofence to activate the alarm of a calendar item", with `title`, `geoLocation` and `radius`.
- **`url`, `attendees` and `hasRecurrenceRules` belong to `EKCalendarItem`**, not `EKEvent`. `EKEvent` inherits them.
- **The change notification gives no detail**: "Individual changes are not described."
- **Only the cancelled status is meant to be acted on**; Apple calls the other statuses informational.
- **RFC 6638 does not decide "kept or removed"** for a cancelled invitation. It says the server updates the attendee's copy following RFC 5546.
- **Apple's own spec says "this and future" edits commonly split a series into two identifiers** and reset replies.
- **The app-specific password article never mentions CalDAV.** The only Apple sentence tying iCloud calendars to CalDAV is in the iCloud data security overview.
- **iCloud for Windows needs classic Outlook and an @icloud.com address**, and an Apple device set up first.
- **The Calendar scripting dictionary does offer a documented "show this event" command on Mac**, which is the only documented way to open a specific event in Calendar on any platform.
