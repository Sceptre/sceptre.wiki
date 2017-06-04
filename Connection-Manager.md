The Connection Manager handles all calls made to AWS via Boto3. A single Connection Manager is instantiated per Environment, and is tied to a single region and/or assumed role. 

Boto calls should be made via `ConnectionManager.call()`, which handles client instantiation, and retries Boto calls in the event of API request limits being hit.