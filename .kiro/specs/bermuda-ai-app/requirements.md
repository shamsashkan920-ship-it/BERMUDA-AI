# Requirements Document: BERMUDA AI

## Introduction

BERMUDA AI is an advanced Flutter mobile application that combines a sports social network, AI-powered tournament management, and a game hub with three real-time multiplayer mini-games (Carrom, 8-Ball Pool, Street Soccer). The system uses Gemini AI for intelligent tournament creation and management, voice control with the wake word "برمودا" (Bermuda), and Supabase as the primary backend (PostgreSQL + Auth + Realtime + Storage). Firebase is used exclusively for FCM push notifications and analytics.

The application aims to deliver an ultra-modern user experience with glassmorphism design, neon gradients, micro-interactions, and AI-powered features that enable users to intelligently manage sports tournaments, challenge friends, and participate in competitive mini-games.

## Glossary

- **System**: The BERMUDA AI mobile application
- **User**: A registered person using the application
- **Tournament**: An organized competition structure with participants and matches
- **Match**: A single game between two participants in a tournament
- **Game_Session**: A real-time multiplayer game instance
- **Post**: User-generated content in the social feed
- **AI_Master**: The Gemini AI-powered tournament and voice control system
- **Wake_Word**: The voice trigger "برمودا" that activates voice control
- **Leaderboard**: Ranked list of players by score for each game type
- **Supabase**: The backend service providing database, auth, realtime, and storage
- **RLS**: Row Level Security policies in Supabase PostgreSQL
- **Edge_Function**: Server-side function running on Supabase
- **FCM**: Firebase Cloud Messaging for push notifications
- **Score_Validation**: Server-side verification of game scores to prevent cheating
- **Realtime_Sync**: Live synchronization of data across multiple clients
- **Session**: An authenticated user's active connection to the system

## Requirements

### Requirement 1: User Authentication

**User Story:** As a user, I want to securely authenticate using email/password or Google Sign-In, so that I can access my personalized content and maintain my profile.

#### Acceptance Criteria

1. WHEN a user provides valid email and password, THE System SHALL authenticate the user and create a session
2. WHEN a user provides invalid credentials, THE System SHALL reject authentication and display an error message
3. WHEN a user selects Google Sign-In, THE System SHALL authenticate via Google OAuth and create a session
4. WHEN a user signs out, THE System SHALL invalidate the session and clear local authentication data
5. WHEN a session expires after 7 days of inactivity, THE System SHALL require re-authentication
6. WHEN a user requests password reset, THE System SHALL send a reset email via Supabase Auth
7. IF a user attempts more than 5 login failures within 15 minutes, THEN THE System SHALL temporarily block further attempts

### Requirement 2: User Profile Management

**User Story:** As a user, I want to manage my profile information and view my statistics, so that I can personalize my presence and track my performance.

#### Acceptance Criteria

1. WHEN a user updates their username, THE System SHALL validate uniqueness and update the profile
2. WHEN a user uploads an avatar image, THE System SHALL compress it to maximum 1MB and store it in Supabase Storage
3. WHEN a user updates their bio, THE System SHALL validate it is maximum 500 characters
4. THE System SHALL display user statistics including total games played, wins, losses, and tournaments
5. WHEN a user views their profile, THE System SHALL show game-specific statistics for each game type
6. THE System SHALL calculate and display the user's current rank for each game type
7. WHEN a user updates settings, THE System SHALL persist them to Supabase and sync across devices

### Requirement 3: Social Feed

**User Story:** As a user, I want to view and interact with a social feed of posts, so that I can stay connected with the community and share my achievements.

#### Acceptance Criteria

1. WHEN a user opens the feed, THE System SHALL display posts with infinite scroll pagination (20 posts per page)
2. WHEN new posts are created by others, THE System SHALL update the feed in real-time via Supabase Realtime
3. WHEN a user creates a post, THE System SHALL validate content is between 1-2000 characters
4. WHEN a user likes a post, THE System SHALL increment the like count and mark it as liked by the user
5. WHEN a user unlikes a post, THE System SHALL decrement the like count and remove the like marker
6. WHEN a user adds a comment, THE System SHALL append it to the post and increment the comment count
7. WHEN a user shares a post, THE System SHALL increment the share count
8. WHEN a user scrolls to 80% of the current page, THE System SHALL prefetch the next page of posts

### Requirement 4: Friend Management

**User Story:** As a user, I want to add and manage friends, so that I can challenge them and view their activities.

#### Acceptance Criteria

1. WHEN a user sends a friend request, THE System SHALL create a pending friendship record
2. WHEN a user accepts a friend request, THE System SHALL update the friendship status to active
3. WHEN a user removes a friend, THE System SHALL delete the friendship record
4. THE System SHALL display a list of the user's friends with online status
5. WHEN a friend comes online, THE System SHALL update their status in real-time
6. WHEN viewing a friend's profile, THE System SHALL display their public statistics and recent activities

### Requirement 5: AI Tournament Generation

**User Story:** As a user, I want to create tournaments using AI assistance, so that I can quickly organize competitions with optimal structure.

#### Acceptance Criteria

1. WHEN a user requests tournament creation with participants list, THE AI_Master SHALL generate a tournament structure via Gemini API
2. WHEN generating a knockout tournament, THE System SHALL validate participant count is a power of 2 (4, 8, 16, 32, or 64)
3. WHEN generating a knockout tournament with n participants, THE System SHALL create exactly n-1 matches
4. WHEN generating tournament schedule, THE AI_Master SHALL provide reasoning for the structure
5. WHEN AI service is unavailable, THE System SHALL fall back to template-based tournament generation
6. THE System SHALL store the generated tournament structure in Supabase database
7. WHEN a tournament is created, THE System SHALL assign each participant to exactly one match per round

### Requirement 6: Tournament Management

**User Story:** As a tournament creator, I want to manage matches and update results, so that I can track tournament progress.

#### Acceptance Criteria

1. WHEN a match result is submitted, THE System SHALL validate the winner is one of the two participants
2. WHEN a match is completed, THE System SHALL update the tournament bracket in real-time
3. WHEN all matches in a round are completed, THE System SHALL advance winners to the next round
4. WHEN the final match is completed, THE System SHALL mark the tournament as completed
5. THE System SHALL display the tournament bracket with current match statuses
6. WHEN viewing a tournament, THE System SHALL show match schedule with dates and times
7. WHEN a tournament result is finalized, THE System SHALL create a social feed post announcing the winner

### Requirement 7: Voice Control with Wake Word

**User Story:** As a user, I want to control the app using voice commands with the wake word "برمودا", so that I can interact hands-free.

#### Acceptance Criteria

1. WHEN voice control is enabled in settings, THE System SHALL continuously listen for the wake word "برمودا"
2. WHEN the wake word is detected, THE System SHALL start speech recognition and provide audio feedback
3. WHEN a voice command is recognized, THE System SHALL parse it and identify the command type
4. WHEN a valid command is parsed, THE System SHALL execute the corresponding action
5. WHEN command execution completes, THE System SHALL provide TTS feedback in Persian (fa-IR)
6. IF voice recognition fails, THEN THE System SHALL prompt the user to repeat the command
7. WHEN voice control is disabled, THE System SHALL stop wake word detection

### Requirement 8: AI-Powered Features

**User Story:** As a user, I want AI to predict tournament winners and generate social reports, so that I can get insights and entertainment.

#### Acceptance Criteria

1. WHEN a user requests winner prediction, THE AI_Master SHALL analyze participant statistics and provide a prediction
2. WHEN a match completes, THE AI_Master SHALL generate a humorous social report via Gemini API
3. WHEN chatting with AI, THE System SHALL stream responses for improved perceived performance
4. WHEN AI API rate limit is reached, THE System SHALL use cached responses for similar queries
5. THE System SHALL cache AI responses for 24 hours to optimize API usage
6. WHEN AI service times out after 10 seconds, THE System SHALL fall back to cached or template responses

### Requirement 9: Game Session Creation

**User Story:** As a user, I want to create and join game sessions, so that I can play multiplayer games with others.

#### Acceptance Criteria

1. WHEN a user creates a Carrom session, THE System SHALL allow 2-4 players
2. WHEN a user creates a Pool session, THE System SHALL allow exactly 2 players
3. WHEN a user creates a Street Soccer session, THE System SHALL allow exactly 2 players
4. WHEN a session is created, THE System SHALL set status to waiting
5. WHEN minimum players join, THE System SHALL change status to active
6. IF a session remains in waiting status for more than 30 minutes, THEN THE System SHALL automatically cancel it
7. WHEN a user joins a session, THE System SHALL add them to the players list and broadcast the update

### Requirement 10: Real-time Multiplayer Gameplay

**User Story:** As a player, I want to play games in real-time with synchronized state, so that I have a fair and responsive gaming experience.

#### Acceptance Criteria

1. WHEN a player performs an action, THE System SHALL broadcast it to all players in the session via Supabase Realtime
2. WHEN multiple players send actions simultaneously, THE System SHALL resolve conflicts based on timestamp priority
3. WHEN game state updates, THE System SHALL synchronize all clients to the same state within 100ms
4. THE System SHALL maintain 60 FPS rendering performance during gameplay
5. WHEN network latency exceeds 500ms, THE System SHALL display a connection warning
6. WHEN a player disconnects, THE System SHALL pause the game and wait 30 seconds for reconnection
7. IF a player does not reconnect within 30 seconds, THEN THE System SHALL forfeit the game for that player

### Requirement 11: Score Validation and Anti-Cheat

**User Story:** As a player, I want scores to be validated server-side, so that the leaderboard is fair and cheating is prevented.

#### Acceptance Criteria

1. WHEN a player submits a score, THE System SHALL validate it via Supabase Edge Function
2. WHEN validating score, THE Edge_Function SHALL verify it does not exceed maximum possible score for the game type
3. WHEN validating score, THE Edge_Function SHALL verify game duration is realistic for the achieved score
4. WHEN validating score, THE Edge_Function SHALL verify action sequence is logically consistent
5. IF score validation fails, THEN THE System SHALL reject the score and log the incident
6. IF a user has 3 failed validations within 24 hours, THEN THE System SHALL temporarily ban them from leaderboard
7. WHEN score is validated successfully, THE System SHALL update the leaderboard

### Requirement 12: Leaderboard Management

**User Story:** As a player, I want to view leaderboards for each game, so that I can see my ranking and compete with others.

#### Acceptance Criteria

1. THE System SHALL maintain separate leaderboards for each game type (Carrom, Pool, Street Soccer)
2. WHEN displaying a leaderboard, THE System SHALL sort entries by score in descending order
3. WHEN a player's score updates, THE System SHALL recalculate their rank
4. THE System SHALL display top 100 players for each leaderboard
5. WHEN viewing a leaderboard entry, THE System SHALL show username, avatar, score, rank, games played, and wins
6. THE System SHALL support filtering leaderboards by scope (global, friends, weekly)
7. WHEN a new high score is achieved, THE System SHALL send a push notification to the player

### Requirement 13: Challenge System

**User Story:** As a user, I want to challenge friends to games, so that I can compete directly with people I know.

#### Acceptance Criteria

1. WHEN a user challenges a friend, THE System SHALL create a challenge notification
2. WHEN a challenge is sent, THE System SHALL send a push notification via FCM to the challenged user
3. WHEN a user accepts a challenge, THE System SHALL create a game session with both players
4. WHEN a user declines a challenge, THE System SHALL notify the challenger
5. IF a challenge is not responded to within 24 hours, THEN THE System SHALL automatically expire it
6. WHEN a challenge game completes, THE System SHALL create a social feed post with the result
7. THE System SHALL track challenge win/loss statistics separately from regular games

### Requirement 14: Push Notifications

**User Story:** As a user, I want to receive push notifications for important events, so that I stay informed about activities.

#### Acceptance Criteria

1. WHEN a user receives a friend request, THE System SHALL send a push notification
2. WHEN a user is challenged to a game, THE System SHALL send a push notification
3. WHEN a tournament match is scheduled, THE System SHALL send a reminder notification 1 hour before
4. WHEN a user's post receives a like or comment, THE System SHALL send a notification
5. WHEN a user achieves a new high score, THE System SHALL send a congratulatory notification
6. WHERE notifications are disabled in settings, THE System SHALL not send push notifications
7. WHEN a notification is tapped, THE System SHALL navigate to the relevant screen

### Requirement 15: Image Management

**User Story:** As a user, I want to upload and view images efficiently, so that the app performs well even with many images.

#### Acceptance Criteria

1. WHEN a user uploads an image, THE System SHALL compress it to maximum 1MB before upload
2. WHEN displaying images, THE System SHALL use cached versions from local storage
3. WHEN an image is not cached, THE System SHALL display a shimmer placeholder during loading
4. IF image loading fails, THEN THE System SHALL display a default placeholder image
5. THE System SHALL lazy load images in the feed as they enter the viewport
6. THE System SHALL use Supabase Storage CDN for image delivery
7. WHEN uploading avatar, THE System SHALL resize it to 200x200 pixels

### Requirement 16: Offline Capability

**User Story:** As a user, I want the app to handle offline scenarios gracefully, so that I can still view cached content when disconnected.

#### Acceptance Criteria

1. WHEN internet connection is lost, THE System SHALL display a "connection lost" banner
2. WHEN offline, THE System SHALL display cached feed posts and profile data
3. WHEN offline, THE System SHALL queue user actions for later synchronization
4. WHEN connection is restored, THE System SHALL sync queued actions with exponential backoff retry
5. WHEN offline, THE System SHALL disable real-time features (games, live feed updates)
6. WHEN connection is restored, THE System SHALL display a "connection restored" notification
7. IF sync fails after 3 retries, THEN THE System SHALL notify the user of the failure

### Requirement 17: Data Privacy and Security

**User Story:** As a user, I want my data to be secure and private, so that I can trust the application with my information.

#### Acceptance Criteria

1. THE System SHALL encrypt all data in transit using HTTPS/WSS
2. THE System SHALL store all sensitive data encrypted at rest in Supabase
3. THE System SHALL implement Row Level Security policies for all database tables
4. WHEN a user requests data export, THE System SHALL provide all their data in JSON format
5. WHEN a user requests account deletion, THE System SHALL permanently delete all their data within 30 days
6. THE System SHALL not share user data with third parties without explicit consent
7. THE System SHALL validate and sanitize all user inputs to prevent XSS attacks

### Requirement 18: Performance Optimization

**User Story:** As a user, I want the app to be fast and responsive, so that I have a smooth experience.

#### Acceptance Criteria

1. WHEN rendering game frames, THE System SHALL maintain 60 FPS (frame time < 16ms)
2. WHEN loading the social feed, THE System SHALL display the first page within 2 seconds
3. THE System SHALL keep memory usage below 200MB during normal operation
4. WHEN performing database queries, THE System SHALL use appropriate indexes for optimization
5. THE System SHALL throttle real-time updates to maximum 10 updates per second
6. WHEN multiple state updates occur, THE System SHALL batch them to minimize rebuilds
7. THE System SHALL use object pooling for frequently created game objects

### Requirement 19: Input Validation

**User Story:** As a system administrator, I want all user inputs to be validated, so that data integrity is maintained.

#### Acceptance Criteria

1. WHEN a user enters an email, THE System SHALL validate it matches email format
2. WHEN a user creates a username, THE System SHALL validate it is 3-20 characters and alphanumeric with underscores
3. WHEN a user enters a bio, THE System SHALL validate it is maximum 500 characters
4. WHEN a user creates a post, THE System SHALL validate content is 1-2000 characters
5. WHEN a user uploads an image, THE System SHALL validate it is a supported format (JPEG, PNG, WebP)
6. WHEN a user creates a tournament name, THE System SHALL validate it is 3-100 characters
7. THE System SHALL perform validation on both client and server sides

### Requirement 20: Error Handling and Recovery

**User Story:** As a user, I want clear error messages and recovery options, so that I can resolve issues easily.

#### Acceptance Criteria

1. WHEN an error occurs, THE System SHALL display a user-friendly message in Persian
2. WHEN authentication fails, THE System SHALL offer "retry" and "reset password" options
3. WHEN network connection is lost, THE System SHALL automatically retry with exponential backoff
4. WHEN AI service is unavailable, THE System SHALL fall back to template-based alternatives
5. WHEN score validation fails, THE System SHALL allow the user to continue playing with previous score
6. THE System SHALL log all errors to Firebase Crashlytics for monitoring
7. WHEN a critical error occurs, THE System SHALL provide a "report issue" option

### Requirement 21: Analytics and Monitoring

**User Story:** As a product owner, I want to track user behavior and app performance, so that I can make data-driven improvements.

#### Acceptance Criteria

1. THE System SHALL track user authentication events via Firebase Analytics
2. THE System SHALL track game session starts, completions, and durations
3. THE System SHALL track tournament creation and completion events
4. THE System SHALL track voice command usage and success rates
5. THE System SHALL track app crashes and errors via Firebase Crashlytics
6. THE System SHALL track screen views and navigation patterns
7. THE System SHALL respect user privacy settings and allow analytics opt-out

### Requirement 22: Localization

**User Story:** As a Persian-speaking user, I want the app interface in Persian, so that I can use it comfortably.

#### Acceptance Criteria

1. THE System SHALL display all UI text in Persian (Farsi)
2. THE System SHALL use RTL (right-to-left) layout for Persian text
3. THE System SHALL format dates and times according to Persian calendar and locale
4. THE System SHALL use Persian numerals in the UI
5. WHEN using TTS, THE System SHALL speak in Persian (fa-IR locale)
6. WHEN using voice recognition, THE System SHALL recognize Persian speech
7. THE System SHALL support English for technical terms and game names where appropriate

### Requirement 23: UI/UX Design

**User Story:** As a user, I want a modern and visually appealing interface, so that I enjoy using the app.

#### Acceptance Criteria

1. THE System SHALL use glassmorphism design with frosted glass effects
2. THE System SHALL use neon gradient colors for highlights and accents
3. THE System SHALL implement micro-interactions for user actions (button presses, swipes)
4. THE System SHALL use Orbitron font for headers and Inter/Roboto for body text
5. THE System SHALL provide smooth animations with 60 FPS performance
6. THE System SHALL use Lottie animations for loading states and celebrations
7. WHERE haptics are enabled, THE System SHALL provide haptic feedback for interactions

### Requirement 24: Game Physics and Mechanics

**User Story:** As a player, I want realistic game physics, so that games feel authentic and enjoyable.

#### Acceptance Criteria

1. WHEN playing Carrom, THE System SHALL simulate realistic striker and coin physics
2. WHEN playing Pool, THE System SHALL simulate realistic ball collisions and friction
3. WHEN playing Street Soccer, THE System SHALL simulate realistic ball movement and player controls
4. THE System SHALL use Flame engine's built-in physics for collision detection
5. THE System SHALL use spatial hashing for efficient collision detection
6. THE System SHALL limit particle effects to maintain 60 FPS performance
7. THE System SHALL use sprite sheets for optimized rendering

### Requirement 25: Tournament Types Support

**User Story:** As a tournament organizer, I want to create different tournament types, so that I can organize various competition formats.

#### Acceptance Criteria

1. THE System SHALL support knockout tournament type with single elimination
2. THE System SHALL support league tournament type with round-robin format
3. WHEN creating a knockout tournament, THE System SHALL validate participant count is a power of 2
4. WHEN creating a league tournament, THE System SHALL generate all possible match combinations
5. THE System SHALL allow scheduling matches with specific dates and times
6. THE System SHALL support tournament status: draft, scheduled, active, completed, cancelled
7. WHEN a tournament is cancelled, THE System SHALL notify all participants

### Requirement 26: Content Moderation

**User Story:** As a community manager, I want to moderate inappropriate content, so that the platform remains safe and respectful.

#### Acceptance Criteria

1. WHEN a post contains profanity, THE System SHALL filter or flag it
2. WHEN a user reports content, THE System SHALL create a moderation ticket
3. WHEN content is flagged multiple times, THE System SHALL automatically hide it pending review
4. THE System SHALL provide an admin panel for content review
5. WHEN a user is banned, THE System SHALL prevent them from posting and commenting
6. THE System SHALL allow users to block and mute other users
7. WHEN content is removed, THE System SHALL notify the author with the reason

### Requirement 27: Session Management

**User Story:** As a user, I want my session to be managed securely, so that my account remains protected.

#### Acceptance Criteria

1. WHEN a user logs in, THE System SHALL create a session with JWT token
2. THE System SHALL refresh tokens automatically before expiration
3. WHEN a session expires after 7 days of inactivity, THE System SHALL require re-authentication
4. WHEN a user logs in from a new device, THE System SHALL send a security notification
5. THE System SHALL allow users to view and revoke active sessions
6. WHEN a user changes password, THE System SHALL invalidate all existing sessions
7. THE System SHALL store session tokens securely using platform keychain

### Requirement 28: Database Integrity

**User Story:** As a system administrator, I want database integrity to be maintained, so that data remains consistent and reliable.

#### Acceptance Criteria

1. THE System SHALL enforce foreign key constraints for all relationships
2. WHEN a user is deleted, THE System SHALL cascade delete or nullify related records appropriately
3. THE System SHALL enforce unique constraints on email and username fields
4. THE System SHALL use database transactions for multi-step operations
5. WHEN concurrent updates occur, THE System SHALL use optimistic locking to prevent conflicts
6. THE System SHALL maintain referential integrity between tournaments and matches
7. THE System SHALL validate all data types and constraints at the database level

### Requirement 29: API Rate Limiting

**User Story:** As a system administrator, I want to implement rate limiting, so that the system is protected from abuse.

#### Acceptance Criteria

1. THE System SHALL limit login attempts to 5 per 15 minutes per IP address
2. THE System SHALL limit post creation to 10 posts per hour per user
3. THE System SHALL limit friend requests to 20 per day per user
4. THE System SHALL limit game session creation to 50 per hour per user
5. THE System SHALL limit AI API calls to prevent quota exhaustion
6. WHEN rate limit is exceeded, THE System SHALL return an appropriate error message
7. THE System SHALL implement exponential backoff for failed API requests

### Requirement 30: Backup and Recovery

**User Story:** As a system administrator, I want automated backups, so that data can be recovered in case of failure.

#### Acceptance Criteria

1. THE System SHALL perform daily automated backups of the Supabase database
2. THE System SHALL retain backups for 30 days
3. THE System SHALL store backups in a separate geographic region
4. THE System SHALL test backup restoration monthly
5. WHEN a critical failure occurs, THE System SHALL support point-in-time recovery
6. THE System SHALL backup user-uploaded images in Supabase Storage
7. THE System SHALL document the recovery procedure for administrators
