# Rate Limits with Samedis.care API

We enforce API call rate limits to protect our infrastructure from excessive request rates, to keep Close fast and stable for everyone. These limits are high enough that typical API workflows aren't affected. However, please do code your integration to follow the rule below:

If you receive a response status code of `429` (Too Many Requests), please sleep/pause for the number of seconds specified by the `Retry-After` value before making additional requests to that endpoint.

If no exception is defined, all controllers have the following number of requests per minute:

```
  index: 100,
  show: 100,
  create: 25,
  update: 25,
  destroy: 25
```

If you do need a higher limit, you can choose to use `sync.samedis.care` host. To use this host, you need to subscribe to use Sync-API.

## Sample Code to handle rate limit

**C-Sharp using RESTsharp**

```
if (response.StatusCode == HttpStatusCode.TooManyRequests)
{
  var retryAfterHeader = response.Headers?.FirstOrDefault(h => h.Name?.Equals("Retry-After", StringComparison.OrdinalIgnoreCase) == true);
  if (retryAfterHeader != null && retryAfterHeader.Value != null)
  {
    if (int.TryParse(retryAfterHeader.Value.ToString(), out var retryAfterSeconds))
    {
      Thread.Sleep(retryAfterSeconds * 1000);
      response = client.ExecuteGet(request);
    }
  }
}
```

**Python**

```
import requests
import time

def make_request():
    url = "your_api_endpoint"
    response = requests.get(url)

    if response.status_code == 429:  # HTTP status code for "Too Many Requests"
        retry_after_header = response.headers.get("Retry-After")

        if retry_after_header is not None:
            retry_after_seconds = int(retry_after_header)

            # Sleep for the specified time before retrying the request
            time.sleep(retry_after_seconds)

            # Retry the request
            response = requests.get(url)

    return response

# Example usage
response = make_request()

# Process the response as needed
print(response.status_code)
print(response.text)
```
