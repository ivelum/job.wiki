If you speak Russian, check out our webinar, ["How to push to prod many times a
day and not break anything"](https://youtu.be/pt_MkFT51aA). It covers the many
of the same topics discussed only briefly below.

### Priorities

Speed and development quality are our top priorities. These two requirements
often contradict each other, but not always. We are constantly trying something new
and searching for solutions that bring the optimal balance between speed
and quality. Almost everything that is listed below contributes in one way or
another to accelerating development or improving its quality.

### Development Framework

Our key development framework is getting competent people involved
and letting them organize their work as they see fit. A few years ago,
when SCRUM was at the height of fashion, we too were tempted to try it. We won't do that again.:-)

### Communication with the customer

All our developers are able to communicate with the customer directly. There are
no games of telephone between layers of managers, analysts, etc. We have
managers, but their role is not being a vessel of information, but rather to solve various
organizational issues, helping developers fully focus on the project and not
get distracted by unrelated details. Of course they also help solve communication problems in communication when they arise.

In communicating with the customer, we try to keep our work as transparent as
possible and demonstrate results frequently. In return for our openness, we ask
our customers not to require us to make time estimates whenever possible.Estimates have
a negative impact on the development process; they slow it down and create
distorted ideas about reality among project participants. If a deadline is to be
met, we try to follow this approach, [Fix Time and Budget, Flex Scope](https://gettingreal.37signals.com/ch02_Fix_Time_and_Budget_Flex_Scope.php).

### Testing

We don't have any dedicated testers. We used to have them, but gradually came to
a point where it became the responsibility of the developers to test their own
work, because it is faster and more efficient. Naturally, we actively rely on 
automated testing. Recommended literature on this topic:
- [Write tests. Not too many. Mostly integration.](https://kentcdodds.com/blog/write-tests)
- [How Google tests software](https://www.google.com/search?q=how+google+tests+software)

### GitHub

All the code is stored on GitHub, and not just the code. Server configuration 
options, deployment scripts, documentation, wikis - all here.

### AWS

Most of our projects are hosted by Amazon Web Services and we actively use the
platform's features.


### Automated server setup

We aim for "ubiquitous automation". We are guided by the maxim "no manual
procedures on the server". Everything involved with how servers are setup and
how code gets pushed to production is fully automated. We also require automatic
backups of any valuable data that may be stored on our servers.
Thanks to this policy, combined with our use of cloud hosting,
ensures that a failure of any of our servers is no catastrophe─we can always re-create its fully functional copy within minutes.

### Automated setup of the developer environment

Setup is fully automated based on Docker Compose and auxiliary scripts. For
development, we use the same image for the project environment as the one in production.

### Continuous Deployment

For all of our our projects, we push code to production continously. Commits in
the master branch immediately initiate an immediate automated Jenkins build
of the project that runs critical tests. If everything passes, the new version
is immediately pushed to production.

The build scripts in production are configured so that users don't notice
anything, and we try to eliminate the probability of downtime. This allows us
to push code to production frequently─several or even dozens of
times a day─and to do so constantly .

Well-configured layout scripts are very helpful for Zero Downtime, but there are
things a developer needs to keep an eye on, in particular the approach to database migration. Here
is a recommended article on how to migrate a database in prod without
downtime:

- [How We Release So Frequently](https://sbg.technology/2016/02/02/how-we-release-so-frequently/)

### Monitoring

Monitoring is the most important tool for ensuring a stable operation. We
use Sentry for error monitoring, and Datadog and AWS CloudWatch for monitoring
servers and applications.

### The Master Branch is the only Branch

It's a conventional practice in the industry to create a new branch whenever work
begins on a large new feature. Only once the
feature is complete is the branch merged with
master. In theory, such isolation prevents
new code from disrupting user or developer activity. In practice, the merge typically brings an ensuing period of instability
that lasts until the integration issues have been resolved.

However, we use Continuous Deployment and release several times a day. As a
result, this approach to versioning is unsuitable for multiple reasons.
First, the sudden appearance of a large block of new code in the master branch
makes code review difficult and issues become easier to miss. Second, our projects advance at a velocity that
would make it extremely impractical for developers to stay isolated on their branch for
any extended period of time. By the time they start merging, the
master will already have become so different that integration will be labor-intensive
and error-prone.

Sometimes, in exceptional cases, we create additional branches to the master,
but we try to make sure that they don't live long and are removed as soon as
possible. If you haven't mastered our development process very well yet, here's
a good rule of thumb: when determining if you should create a new public
branch, the answer is "no, no". Of course, this only applies to branches in the main Github repository. If
for whatever reason you are comfortable working with branches in your local
development environment, please do so. But no branches should be in the
main repository, and neither should any traces of branching(eg, commits like
"merge").

### Code review

Code review does not block the development flow, because it is carried out post facto, after the code hits  master. In our experience, this provides
the best balance of code quality, development speed, developer comfort.

Reviewing all code before it reaches production creates a bottleneck in two
directions. While  developers wait (sometimes for
several days) for their code to pass review, they switch to some other task,
returning the original one only when the review is finished. On the other side,
trying to minimize delays caused by code reviews leads to frequent
distractions for reviewers, as they are constantly pulled from their current
work to review each new incoming commit.

The main argument for reviewing code before publishing is that doing so reduces the
probability of introducing problematic code into the main branch. However, for our development practices, this approach would be ineffective. First, heavy automation already heavily reduces the number of issues that could be detected in the code tree.
The deploy flow automatically blocks unlinted code, and tests block basic code
regressions from ever passing. Second, our developers are experienced and we
trust that it is very unlikely that they would introduce some critical problem into
production. The typical problems we find in review are sub-optimal or inconsistent
code implementations, and code that misses some edge case. Fixing such problems
post facto does not pose any serious risk to the overall stability of the
system, and at the same time allows developers to deliver their code much faster
and with minimum context switching.
