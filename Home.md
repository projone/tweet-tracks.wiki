Welcome to the tweet-tracks wiki!

## Youtube step by step process for API Key  access and operation parameters

[Youtube - API document](https://developers.google.com/youtube/v3/getting-started)

# Access parameters for Youtube Api Key 
the videos.rate method associates a user rating with a video, and the thumbnails.set method uploads a video thumbnail image to YouTube and associates it with a video.

Operations
list	Retrieves (GET) a list of zero or more resources.
insert	Creates (POST) a new resource.
update	Modifies (PUT) an existing resource to reflect data in your request.
delete	Removes (DELETE) a specific resource.
The API currently supports methods to list each of the supported resource types, and it supports write operations for many resources as well.

# Part Parameters

How to use the part parameter

The part parameter is a required parameter for any API request that retrieves or returns a resource. The parameter identifies one or more top-level (non-nested) resource properties that should be included in an API response. For example, a video resource has the following parts:

snippet
contentDetails
fileDetails
player
processingDetails
recordingDetails
statistics
status
suggestions
topicDetails