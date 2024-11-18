Green Quest is designed with a microservices architecture, where each service focuses on a specific functionality:

# Key Components
1. UserProfileComponent:

Manages user data, profiles, and friends.
Interfaces: ProfileManagement, FriendsInterface.
2. ChallengeComponent:

Handles daily challenges and updates progress.
Interfaces: ChallengeManagement.
3. CoinsManagementComponent:

Tracks coins earned by completing challenges.
4. Interfaces: CoinsTracking.
# API Gateway
The API Gateway will route requests to appropriate microservices, ensuring modularity and scalability.

