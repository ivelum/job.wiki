
We don't just develop software for our customers. We also support it. Naturally,
accidents and various incidents sometimes occur. Below is the standard order of our
of our incident response, which strongly recommended for all development
teams in ivelum.

By incident, we mean a critical situation that requires an immediate response.
Examples of incidents are downtimes of any project in production or a serious
breakdowns of key functionalities. Non-critical problems that can wait at least
one working before they are resolved are not counted as incidents.

### First Reaction

Responding to incidents is the direct responsibility of all engineers at ivelum.
If critical problems the production are detected, the person who is in the
nearest proximity to the problem should deal with it. This would be the person who is online now or has received a signal from the
automated notification system) starts to deal with it. If there is no one online
and the problem is detected by the client themselves, then they will call the
mobile numbers of people closest to the project. Order of action:

1. In a public chat channel, immediately confirm to the client that you are online have begun to study the issue;
2. Make an initial diagnosis to understand if the problem is reproducible and to
   understand what level the problem is on, eg application problem,
   infrastructure, third-party provider problem, content problem, etc;
3. Identify who can solve this problem. If you are able to do it yourself, this
   means confirming to the client that you have already started working on the
   solution. If this is not your project or you are having difficulty deciding
   how to solve it,
   try to contact someone from the team supporting this project and involve them
   in the decision. If this is a problem with a third-party provider, then
   send a request to that provider's technical support (if applicable) and think
   about what workarounds can be done internally; 
4. In any case, you should maintain regular communication with the client
   through a public chat channel, and maintain this communication until the
   problem is resolved, or until you and the client have agreed that the problem is not critical and its
   resolution can wait;
5. If the incident was a serious one, and included a long interruption of production work, data loss or other noticeable losses for the client (including reputational losses), then inform the client that the next business day he will receive a detailed postmortem on the incident. 

IMPORTANT: even if the case seems obvious to you, do not rush to provide a
detailed report immediately, it is better to postpone writing it until the next day.
Experience shows that critical incidents are stressful situations, and analysis
that comes immediately after the incident has been mitigated is usually poor, as
emotions are still running high. In stressful situations, people tend to
blame themselves and may not see the bigger picture For example, they may not
be aware of the shortcomings in the existing processes that created the
conditions giving rise to the problem. Postponing a detailed report for one day gives
you the opportunity to take a fresh look at the situation and discuss it with
the team.

### Postmortem

The postmortem is written by someone from the team supporting the project, and it must be inspected and approved by the team's lead. The report should answer the following questions:

- **What happened?** This part describes the sequence of events that led to the
  incident and provides information about the exact damage caused. If it was a
  service interruption, you should specify which service did not work, whether
  the breakdown was complete or of certain key functionalities. If possible, specify the exact time
  interval when the breakdown occured. If the incident involves the loss or compromise
  of data, specify which specific data had lost or compromised. 

- **How was the problem fixed**? This part describes the actions that the team has taken to solve the problem and the results of these actions.

- **What are the causes of the problem?** This is where we analyze the
  prerequisites for the problem. There may be a variety of aspects: the logic
  governing the software, the architecture of the system, the specifics of the
  development process or the delivery of code to production, the choice of
  unreliable third-party services, the human factor, etc.

- **What have we done or are going to do to minimize these risks in the
  future?** This section describes the specific measures that have been approved
  by the team lead to reduce the risk of similar problems in the future and to minimize
  their damage if they occur.


### Don't put off Taking Action

The measures to prevent similar incidents that you decide upon they must be
implemented. This is an obvious fact, but it's ignored sometimes
in practice. Teams are always busy with work and there are always "other more
important" things to do, so there is a temptation to postpone taking these
measures until the time is right. Don't do that. If you can't do it right now,
then set a task with a clear deadline and an assigned performer, and put it on
the high priority list.
