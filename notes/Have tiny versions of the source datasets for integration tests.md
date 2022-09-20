# Have tiny versions of the source datasets for integration tests

Integration tests are designed to verify that a data pipeline works as a whole. In the simplest case, you just run a pipeline and check that it outputs something meaningful (e.g., an approximately correct number of rows).

Often, a data pipeline would require some hours to run on all the data you have. Some may even take days, especially when the transformations require full scans of the data and cannot be easily parallelized. This is when you may want to think about using different tooling more specific to your data, or more compute power

In this situation, you cannot afford re-running the pipeline every time you do a small change to your code. So development continuity is lost: you have to make complex changes to your code and then test them at once (e.g., run overnight). Often to find a stupid simple error and having to re-run the pipeline again. This  slows down development tremendously, promotes poor code quality (you can no longer afford refactoring), and tempts people to deploy code with no integration tests at all (never do this!) in case when an emergency fix is required.

The solution is to have a version of the source data which is still rich enough to properly test the pipeline logic, and small enough to run all the pipeline in a few minutes maximum. Additionally, the small size enables you to commit these source datasets to git. In this case when something breaks, you will be able to roll back not only the code but also the datasets and see if the problem is due to the data changed or the code changed.

In the simplest case, it may be sufficient to just randomly subsample the source datasets for 100-1000 rows.

However, if your pipeline includes a join of datasets, joining their random subsamples would usually yield an empty dataset. This gets worse if you have multiple joins on different dimensions, which is pretty typical.

The approach that I used in multiple projects was be to subsample the final datasets instead, and then to track back the final records to the source datasets records. 

I also added a few source records which are supposed to be filtered out by the transformations, in order to check if the filtering logic works too.

Tracking back the final records to their sources typically requires some coding to do. You effectively create an auxiliary pipeline which has the original big datasets of the main pipeline as inputs and tiny datasets as outputs.

Last but not least, the code that creates tiny datasets should be of good quality and kept in the same repository as the pipeline code. I saw cases when tiny datasets were created manually in some dirty Jupyter notebook and kept locally on someone's computer. People think "why do this nicely if I am only doing this once?" But in a short time you'll have new data sources in your project, and the schemas of the existing sources will change. The subsampling code should be designed with this in mind, so it'd be easy to rebuild tiny datasets when the need comes.
