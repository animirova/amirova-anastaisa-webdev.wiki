## Description
Overwatch is a 6v6 objective, team-based competitive shooting game released last year by Blizzard Entertainment. Overwatch is quickly rising as an eSport and large amounts of competitive content is being created, but there is no comprehensive system to rank and compile player-created guides, tips, and hero introductions. Because of the large amount of playable heroes with vastly different characteristics, roles, and play-styles, it is difficult for beginners to learn in a structured way. The ability to change characters mid game depending on strategy and situation makes it hard to give general advice on player performance. Therefore, we propose a system that combines both individual coaching and general advice. 

Players need a single resource that can be used to learn how to play the game, whether they are novices or more experienced. However, there also needs to be a way to determine what content is helpful. The goal is to do this in a crowd-sourced way, so that user-decided "helpful" content can be up-voted and submitted content can be commented on. There is also incentive for more experienced players to give advice and coaching to novices, as it can help build reputation in online communities like Twitch.tv and Youtube.

### Potential Domain Objects 
* **Instructional Posts:** Locally or externally hosted guides that can be voted and commented on. 
* **Feedback Posts:** Clips (Youtube videos) uploaded by members who want feedback on their own play. These can also be commented on by either coaches or members. 
* **Comments:** Feedback made by users on posts, both Instructional Posts and Feedback Posts.
* **Votes:** Users can vote on the quality and helpfulness of comments and instructional posts. Votes can be interpreted differently depending on the human-user relationship. For example, a member can vote on a coaches' comment to let them know if it was helpful or not. 
* **Tags:** Coaches and users can categorize content (Instructional Posts and Feedback Posts) with tags on what the post is related to. For example, "general tips" "hero selection" "aiming" "positioning". This can help all 3 types of users search for content relevant to their needs and abilities. 

## Potential Human Users
Potential human users can be categorized into at least 3 classes. 

### Coach
Those with a competitive ranking ("SR") over a certain threshold, as determined by Blizzard API. They are a credible source of instruction, advice, and individual feedback. 
Goals:
- Gain views on their own submitted content (Instructional Posts). 
- Gain "reputation" and credibility by having their YouTube content, websites, or guides up-voted by others. 
- Build their own skills by watching others' play and commenting on Feedback Posts. 

Relationships:
- Coaches can give feedback to members by using comments (a domain object) or votes (a domain object).
- Coaches can up vote or down vote the Instructional Posts of other coaches or members. 

### Members
Can also submit, vote, and comment on content.
Goals:
- Improve their own play by watching and reading guides.
- Submit Feedback Posts, or recorded videos of their own play that can be commented by others. 
- Gain views on their own submitted Instructional Posts. 

Relationships:
- Members can give feedback to other members using comments (a domain object).
- Members can receive feedback from coaches and other members by posting Feedback Posts (a domain object).
- Members can vote and comment on Instructional Posts (a domain object) submitted by coaches or other members. 

### Guests
Can also view other people's content, but cannot vote or post their own. This is to prevent the creation of fake accounts to skew votes and comments. 
Goals:
- Improve their own play by watching and reading guides.