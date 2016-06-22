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
The version store also uses LevelDB and stores the version name as a key and the provinance + delta as a value.  This is used for both check out of existing versions as well as purge of unused local versions.  The version name is identical in form and function to the Apache Maven .m2 directory structure: artifact : group : version nbr (x.y.z).  Use of the terms LATEST and SNAPSHOT are also identical in form and function to the Maven equivalent.
## Version Store
The version store also uses LevelDB and stores the version name as a key and the provinance + delta as a value.  This is used for both check out of existing versions as well as purge of unused local versions.  The version name is identical in form and function to the Apache Maven .m2 directory structure: artifact : group : version nbr (x.y.z).  Use of the terms LATEST and SNAPSHOT are also identical in form and function to the Maven equivalent.
