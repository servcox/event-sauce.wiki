# Introduction
We use this library intensively here at Servco. We've open-sourced it to both give back to the community, but also in the hopes that the community may see what we didn't, and make the library better. We're open to all forms of contribution. 

# Ideas for enhancement
Beyond the usual bug fixes, we're considering the following enhancements next. This is not to say we're not open to anything else, this is just what we've considered so far.
* **Smarter filtering** - currently filters only support "eq", which is somewhat limiting. Add support for "gt", "lt" etc.
* **Filtering using indexes** - currently filters require a full scan of the projection, which could be slow for large datasets. Instead, be smarter and use a PartitionKey/RowKey configuration that doesn't require this.
* **Automatic archiving** - being able to define the logic that triggers a stream being archived. Perhaps we might link a "deleted" event to archive the stream, and an "undeleted" event to unarchive it
* **Performance pass of projection refreshing** - it is possible to improve performance when refreshing projections.
* **Smarter projection refresh logic** - maybe there's a smarter approach to keep projections/indexes up to date when blue/green deployments are being used.
* **Transactions across multiple streams** - currently atomic operations are on a single stream, add support for multiple
* **Store projections in Azure Blob Storage** - consider storing projections in Azure Blob for even further reduced cost. The impact on indexes is unclear. Probably not worth it, but worth considering!

# How to get involved
Start by raising an "Issue" with what you're thinking of doing and let's have a discussion on it. From there we'd love to see a pull request!