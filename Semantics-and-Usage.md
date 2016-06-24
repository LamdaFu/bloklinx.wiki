The operations supported in the Bloklinx metadata enable very efficient and easy to reconcile refresh of derived views and transformations of all kinds, at any point in history.  In addition, batch analytic queries and stream processing are not required to sort or group by "key" in order to get meaningful results.  Bloklinx enables the entire data structure and even the "key" itself to change dynamically over time while maintaining data provenance.  No locking or shared state is required in order to identify the current, correct, and consistent version of data across all data sets.  The design also allows multiple independent actors to participate in multiple data branches in parallel and still be isolated from all other actors who do not wish to see deltas until the deltas are released to a master branch. 
 
## Prerequisites
The historic sids for the selected branch must be loaded into memory as they're used to filter visible data for the client sid.  After the historic sids are loaded the client sid must be added to the list as well.  It is recommended to use a PatriciaTrie or similar data structure to minimize memory and processing overhead.  If other sids add deltas to the selected branch they won't be visible unless a pull occurs for the client sid, at which point the PatriciaTrie should be updated with the new sids.  

## Query Semantics
The process for query is as follows:
* Scan of both the shared repo and local repo (push predicates are possible here)
* Version filter logic (WHERE): sid in (branch sids) && op != 0
* Aggregate logic for interval and ratio values (in SELECT): if(op > 0) return (value) elsif(op < 0) return (value) * -1 else return NaN  

## Query Usage
Excluding the logic to query the shared repo and local repo because these can be implemented in any technology, here are some examples of queries using the flatbuffers [monster schema](https://google.github.io/flatbuffers/flatbuffers_guide_writing_schema.html).

### Count of all Blue monsters
    SELECT COUNT(if(op > 0) return (1) elsif(op < 0) return (1) * -1 else return NaN)
    FROM   monsters
    WHERE  sid in (branch sids) && op != 0
    AND    color = Blue

### Average HP of all monsters
    SELECT SUM(if(op > 0) return (hp) elsif(op < 0) return (hp) * -1 else return NaN) 
         / COUNT(if(op > 0) return (1) elsif(op < 0) return (1) * -1 else return NaN) 
    FROM   monsters
    WHERE  sid in (branch sids) && op != 0
    
### Count of monsters by color
    SELECT color, 
           COUNT(if(op > 0) return (1) elsif(op < 0) return (1) * -1 else return NaN)
    FROM   monsters
    WHERE  sid in (branch sids) && op != 0
    GROUP BY color

Please note that this will return a 0 count for a color that does not currently exist but has existed in the past.  If that isn't the desired behavior, simply filter out anything with a 0 count using a HAVING clause or equivalent.

## Support for Joins
The logic stays consistent and produces correct results even in cases where joins are present.  For example, if we were to join monster to another data set we need only add the WHERE version filter for the new data set and we are off to the races.