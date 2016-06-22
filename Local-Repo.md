The local repo has a strong bias towards LevelDB, but could also use other key / value stores.  Similar to git, the local repo contains committed changes which haven't been pushed upstream.  Users are encouraged to commit as often as they like but push as infrequently as possible.  This helps keep change sets large and assures the system as a whole performs and scales well.  The local repo operates in two modes which can be combined as desired on a per-record basis:
* Check out -> Commit -> Push
* Commit -> Push (no checkout)

The local check out is optional depending on whether the user needs a local snapshot of the data set.  If the user doesn't need a local cache they can just commit and push directly without having to check out first.