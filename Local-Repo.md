The local repo has a strong bias towards LevelDB, but could also use other key / value stores.  Similar to git, the local repo contains committed changes which haven't been pushed upstream.  Users are encouraged to commit as often as they like but push as infrequently as possible.  This helps keep change sets large and assures the system as a whole performs and scales well.  The local repo operates in two modes which can be combined as desired on a per-record basis:
* Check out -> Commit -> Push
* Commit -> Push (no checkout)

The local check out is optional depending on whether the user needs a local snapshot of the data set.  If the user doesn't need a local cache they can just commit and push directly without having to check out first.
## Delta Store
The key is the provenance + delta form the Bloklinx schema, and the value is any flatbuffer with an attached Bloklinx struct.  
* During optional check out of a version large volumes of deltas may be stored in LevelDB
* During commit, the new deltas are stored in LevelDB
* During push, the new deltas are pushed to the cluster and a new version created
* Cleanup can be accomplished by purging existing versions from the local repo
## Version Store
