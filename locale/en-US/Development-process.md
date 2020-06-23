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

<<<<<<< HEAD
Our key development framework is getting competent people involved
in a project and letting them organize their work as they see fit. A few years ago,
when SCRUM was at the height of fashion, we too were tempted to try it. We won't do that again.:-)
=======
Our key methodology for working on the project is get competent people involved
in a project and let them organize the process as they see fit. A few years ago,
when SCRUM was at the height of fashion, we too were tempted to try it and gave
it a try. We won't do that anymore. :-)
>>>>>>> fdff7999d01d015bcdab82385d8471d9f858bbf2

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

For all of our our projects, we push code to production at a continuous supply. Commits in the master branch lead to Jenkins immediately starting an automated build of the project, running critical tests, and if all is well, immediately putting the new version into the production.

The build scripts in production are configured so that users don't notice
anything, and we try to reduce the probability of downtime down to zero. This allows us
to push code to production frequently─several or even dozens of
times a day─and to do so constantly .

Well-configured layout scripts are very helpful for Zero Downtime, but some
things developers an eye on, in particular the approach to database migration. Here
is a recommended article on how to migrate a database in prod without
downtime:

- [How We Release So Frequently] (https://sbg.technology/2016/02/02/how-we-release-so-frequently/)

### Monitoring

Monitoring is the most important component for ensuring a stable operation. We
use Sentry for error monitoring, and Datadog and AWS CloudWatch for monitoring
servers and applications.

### The Master Branch is the only Branch

Creating a new branch to work on large features is common practice for many
projects. The idea is that disruptions from new code will not affect users or
other developers. Then, once the feature is complete, the branch is merged with
master, typically bringing an ensuing period of instability
that lasts until the integration issues are eliminated.

This approach does not work for us because we use Continuous Deployment and release several times a day. Firstly, the sudden appearance of large blocks of new code in the master is undesirable because it makes code review difficult and increases the probability of errors. Secondly, the project is moving forward at such a speed that it is very impractical for developers to stay isolated on their branch for a long period of time. By the time they start pouring in their branch, the master will already look so different that integration will be labor-intensive and easily prone to errors.

Sometimes in some exceptional cases we create additional branches to the master,
but we try to make sure that they don't live long and are removed as soon as
possible. If you haven't mastered our development process very well yet, here's
an example rule - how to determine if you can create a new public branch: "no,
no". Of course, this only applies to branches in the main Github repository. If
for any reason you are comfortable working with branches in your local
development environment, please do so. But no branches should be allowed in the
main repository, and neither should any traces of their use (commits like
"merge").

### Code review

We use non-blocking code logs, which are carried out post facto, after the code hit the master. In our experience, this is the best option that provides the best balance of quality, development speed and comfort for developers.

In case of blocking code logs, developers have to wait (sometimes for several days) for their code to pass through a review, and, accordingly, switch to some other work while waiting, and after getting the results of the review - to return to their previous task. If you try to minimize delays on blocking code reviews, it will lead to frequent distractions for reviewers, as they will be forced to interrupt their current work in order to watch the next commits quickly.

The main argument for blocking code logs is usually to reduce the probability that the problem code will get into the main branch. However, in our practice, this approach is not very effective. Firstly, due to automation we noticeably reduce the number of issues that could be detected in the code tree. Code-style breaks are blocked by printers embedded right into the depression. Regressions of basic functionality are detected by tests. Second, in our experience, we find almost no critical problems in the code tree. The typical problems we find are not quite optimal or inconsistent code, or missing some edge cases. Fixing such problems post facto does not pose any serious risks to the overall stability of the system, but at the same time allows developers to deliver their code much faster and with minimum switching.
