Animal Talk Wiki — Community Features (Developer Guide)
Overview
The Community module lets users share interpreted animal sounds, vote on posts, report inappropriate content, and save favorites for later listening in their profile.

This page documents behavior, API contracts, and extension points for developers.

Feature Set
1) Community Feed
Shows recent posts for a selected animal.
Supports client-side sorting:
Newest
Most Likes
Most Dislikes
Displays post metadata, confidence, translation text, and optional playable audio.
2) Voting
Users can upvote or downvote each post.
Clicking the same vote twice removes that vote (toggle behavior).
Vote totals are recalculated and reflected in feed + profile stats.
3) Reporting Inappropriate Content
Users can report a post.
Reporting is idempotent per user/post (same user cannot create duplicate reports for one post).
Current implementation stores reports for moderation workflows.
4) Favorites
Users can favorite/unfavorite posts from the feed.
Favorites are persisted per user (or anonymous session userId).
Profile page includes a “Your Favorites” section with playback support for saved audio.
5) Profile Integration
Profile shows:
User summary (posts, votes, joined date)
User’s own posts
User’s favorited posts with “Listen” action when audio is present