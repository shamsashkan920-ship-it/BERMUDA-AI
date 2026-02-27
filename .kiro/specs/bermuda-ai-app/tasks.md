# Implementation Plan: BERMUDA AI

## Overview

This implementation plan breaks down the BERMUDA AI Flutter application into actionable coding tasks. The app combines a sports social network, AI-powered tournament management with Gemini AI, voice control with wake word "برمودا", and three real-time multiplayer games (Carrom, 8-Ball Pool, Street Soccer) using Flame engine. The backend uses Supabase (PostgreSQL + Auth + Realtime + Storage) with Firebase for FCM notifications and analytics.

The implementation follows Clean Architecture with Feature-First structure, using Riverpod for state management, and includes comprehensive testing with property-based tests for correctness validation.

## Tasks

- [x] 1. Initial Setup - Project Configuration
  - Create Flutter project with proper package name and configuration
  - Configure pubspec.yaml with all required dependencies (Riverpod, Supabase, Firebase, Flame, Gemini AI, TTS/STT, UI packages)
  - Set up .env file structure for API keys (Supabase URL/Key, Gemini API Key)
  - Configure Android permissions in AndroidManifest.xml (Internet, Audio, Vibrate, Notifications, Camera, Storage)
  - Set up Firebase project and add google-services.json
  - Configure minimum SDK 21, target SDK 34 in build.gradle
  - Create .gitignore entries for .env and sensitive files
  - _Requirements: 17.2, 19.5_

- [ ] 2. Core Architecture and Theme Setup
  - [~] 2.1 Create folder structure following Clean Architecture
    - Set up lib/core, lib/features, lib/shared directories
    - Create subdirectories: data/models, data/repositories, domain/entities, domain/repositories, presentation/screens, presentation/widgets, presentation/controllers
    - _Requirements: All (architectural foundation)_
  
  - [~] 2.2 Implement AppTheme with glassmorphism and neon gradients
    - Create theme/app_theme.dart with ThemeData configuration
    - Define color scheme with neon gradients (purple, cyan, pink)
    - Configure Orbitron font for headers, Inter/Roboto for body text
    - Implement glassmorphism widget with frosted glass effect
    - Add RTL support for Persian text
    - _Requirements: 23.1, 23.2, 23.4, 22.2_
  
  - [~] 2.3 Write property test for theme consistency
    - **Property 21: Serialization Idempotence**
    - **Validates: Requirements 23.1-23.7**
  
  - [~] 2.3 Create SplashScreen with Lottie animation
    - Implement splash screen with app logo and loading animation
    - Add fade transition to next screen
    - _Requirements: 23.6_
  
  - [~] 2.4 Implement AuthGate for routing logic
    - Create auth_gate.dart to check authentication state
    - Route to LoginScreen if not authenticated, HomeScreen if authenticated
    - Listen to Supabase auth state changes
    - _Requirements: 1.1, 27.1_


- [ ] 3. Authentication Module with Supabase
  - [~] 3.1 Create User domain entity and data model
    - Implement lib/features/auth/domain/entities/user.dart
    - Implement lib/features/auth/data/models/user_model.dart with fromJson/toJson
    - Add validation for email format, username (3-20 chars, alphanumeric + underscore)
    - _Requirements: 19.1, 19.2, 23.3_
  
  - [~] 3.2 Write property test for User model serialization
    - **Property 21: Data Serialization Idempotence**
    - **Validates: Requirements 19.1, 19.2**
  
  - [~] 3.3 Create AuthRepository interface and implementation
    - Define lib/features/auth/domain/repositories/auth_repository.dart interface
    - Implement lib/features/auth/data/repositories/auth_repository_impl.dart
    - Implement signInWithEmail, signUpWithEmail, signInWithGoogle, signOut methods
    - Implement getCurrentUser, resetPassword, authStateChanges stream
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.6_
  
  - [~] 3.4 Write unit tests for AuthRepository
    - Mock Supabase client
    - Test successful and failed authentication scenarios
    - Test session management
    - _Requirements: 1.1, 1.2, 1.3_
  
  - [~] 3.5 Create AuthController with Riverpod
    - Implement lib/features/auth/presentation/controllers/auth_controller.dart
    - Manage authentication state (loading, authenticated, error)
    - Expose methods for login, signup, logout
    - _Requirements: 1.1, 1.4_
  
  - [~] 3.6 Build LoginScreen UI
    - Create lib/features/auth/presentation/screens/login_screen.dart
    - Add email and password text fields with validation
    - Add login button with loading state
    - Add Google Sign-In button
    - Add "Forgot Password" link
    - Implement Persian error messages
    - _Requirements: 1.1, 1.2, 1.3, 1.6, 22.1_
  
  - [~] 3.7 Build SignUpScreen UI
    - Create signup_screen.dart with email, username, password fields
    - Add validation and error handling
    - Navigate to home on successful signup
    - _Requirements: 1.1, 19.2_
  
  - [~] 3.8 Write property test for authentication flow
    - **Property 1: Authentication Session Validity**
    - **Property 2: Protected Actions Require Auth**
    - **Property 3: Sign Out Invalidates Session**
    - **Validates: Requirements 1.1, 1.4, 17.3, 27.1**

- [ ] 4. UI Skeleton and Navigation
  - [~] 4.1 Create main navigation structure
    - Implement lib/core/navigation/app_router.dart with named routes
    - Set up bottom navigation bar with 5 tabs (Home/Feed, Tournaments, Games, Profile, AI)
    - Add navigation animations and transitions
    - _Requirements: 23.5_
  
  - [~] 4.2 Create HomeScreen scaffold
    - Build home_screen.dart with app bar and bottom navigation
    - Implement tab switching logic
    - Add floating action button for quick actions
    - _Requirements: 3.1_
  
  - [~] 4.3 Create placeholder screens for main features
    - Create social_feed_screen.dart placeholder
    - Create tournament_list_screen.dart placeholder
    - Create game_hub_screen.dart placeholder
    - Create profile_screen.dart placeholder
    - _Requirements: 3.1, 6.5, 9.1, 2.1_
  
  - [~] 4.4 Implement error handling widgets
    - Create lib/shared/widgets/error_widget.dart with retry button
    - Create lib/shared/widgets/loading_widget.dart with shimmer effect
    - Add Persian error messages
    - _Requirements: 20.1, 20.2, 22.1_

- [~] 5. Checkpoint - Verify basic app structure
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 6. Gemini AI Integration and Voice Control Foundation
  - [~] 6.1 Create AI service configuration
    - Implement lib/core/services/gemini_service.dart
    - Configure Gemini API client with API key from .env
    - Implement error handling and retry logic with exponential backoff
    - Add response caching mechanism (24 hour TTL)
    - _Requirements: 8.5, 8.6_
  
  - [~] 6.2 Implement VoiceControlService
    - Create lib/core/services/voice_control_service.dart
    - Integrate speech_to_text for wake word detection "برمودا"
    - Implement startListening, stopListening, recognizeSpeech methods
    - Integrate flutter_tts for Persian (fa-IR) text-to-speech
    - Add voice command parsing logic
    - _Requirements: 7.1, 7.2, 7.3, 7.5, 22.5, 22.6_
  
  - [~] 6.3 Write property test for voice control flow
    - **Property 24: Wake Word Detection Triggers Listening**
    - **Property 25: Valid Commands Execute Actions**
    - **Validates: Requirements 7.1, 7.2, 7.3**
  
  - [~] 6.4 Create VoiceCommand model and parser
    - Define lib/features/ai/data/models/voice_command.dart
    - Implement command type enum (createTournament, showResults, challengeFriend, playGame, showLeaderboard, unknown)
    - Parse Persian voice commands to structured data
    - _Requirements: 7.3, 7.4_
  
  - [~] 6.5 Build AI chat interface
    - Create lib/features/ai/presentation/screens/ai_chat_screen.dart
    - Implement streaming response display
    - Add voice input button with wake word indicator
    - Show TTS feedback status
    - _Requirements: 7.2, 7.5, 8.3_
  
  - [~] 6.6 Write unit tests for voice command parsing
    - Test Persian command recognition
    - Test command type classification
    - Test parameter extraction
    - _Requirements: 7.3, 7.4_

- [ ] 7. Social Feed with Realtime Updates
  - [ ] 7.1 Create Post and Comment models
    - Implement lib/features/social/data/models/post_model.dart
    - Implement lib/features/social/data/models/comment_model.dart
    - Add validation (content 1-2000 chars, valid URLs)
    - Implement fromJson/toJson with metadata support
    - _Requirements: 3.3, 19.4_
  
  - [ ] 7.2 Write property test for Post model
    - **Property 21: Serialization Idempotence**
    - **Validates: Requirements 3.3, 19.4**
  
  - [ ] 7.3 Create SocialRepository interface and implementation
    - Define lib/features/social/domain/repositories/social_repository.dart
    - Implement lib/features/social/data/repositories/social_repository_impl.dart
    - Implement getRealtimeFeed with Supabase Realtime subscription
    - Implement createPost, likePost, unlikePost, getComments, addComment, sharePost
    - Add pagination support (20 posts per page)
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7_
  
  - [ ] 7.4 Write property tests for social interactions
    - **Property 15: Like Count Consistency**
    - **Property 16: Comment Count Consistency**
    - **Property 17: Like Record Existence**
    - **Validates: Requirements 3.4, 3.5, 3.6**
  
  - [ ] 7.5 Create SocialFeedController with Riverpod
    - Implement lib/features/social/presentation/controllers/social_feed_controller.dart
    - Manage feed state with infinite scroll pagination
    - Handle realtime updates and merge with existing feed
    - Implement optimistic updates for likes/comments
    - _Requirements: 3.1, 3.2, 3.8_
  
  - [ ] 7.6 Build SocialFeedScreen with infinite scroll
    - Create lib/features/social/presentation/screens/social_feed_screen.dart
    - Use InfiniteScrollPagination widget
    - Implement prefetch at 80% scroll position
    - Add pull-to-refresh functionality
    - _Requirements: 3.1, 3.8_
  
  - [ ] 7.7 Create PostCard widget with interactions
    - Build lib/features/social/presentation/widgets/post_card.dart
    - Display user info, content, image, like/comment/share counts
    - Add like button with animation
    - Add comment button to open comment sheet
    - Add share button
    - Implement glassmorphism design
    - _Requirements: 3.4, 3.5, 3.6, 3.7, 23.1_
  
  - [ ] 7.8 Create CreatePostScreen
    - Build create_post_screen.dart with text input and image picker
    - Add character counter (max 2000)
    - Implement image compression (max 1MB)
    - Upload image to Supabase Storage
    - _Requirements: 3.3, 15.1, 19.4_
  
  - [ ] 7.9 Write integration test for social feed flow
    - Test feed loading and pagination
    - Test realtime updates
    - Test post creation and interactions
    - _Requirements: 3.1, 3.2, 3.3_

- [ ] 8. Checkpoint - Verify social feed functionality
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 9. AI Tournament Creator and Visualizer
  - [ ] 9.1 Create Tournament domain models
    - Implement lib/features/tournament/domain/entities/tournament.dart
    - Implement lib/features/tournament/data/models/tournament_model.dart
    - Create Match model with validation
    - Add TournamentType enum (knockout, league, roundRobin)
    - Add validation: knockout requires power of 2 participants (4-64)
    - _Requirements: 5.2, 19.6, 25.3_
  
  - [ ] 9.2 Write property tests for tournament structure
    - **Property 4: Knockout Match Count (n-1)**
    - **Property 5: Knockout Power of Two Participants**
    - **Property 6: Winner Must Be Participant**
    - **Property 7: One Match Per Participant Per Round**
    - **Validates: Requirements 5.2, 5.3, 5.7, 6.1, 25.3**
  
  - [ ] 9.3 Create AITournamentRepository interface and implementation
    - Define lib/features/tournament/domain/repositories/ai_tournament_repository.dart
    - Implement lib/features/tournament/data/repositories/ai_tournament_repository_impl.dart
    - Implement generateTournament using Gemini API
    - Implement predictWinner, generateSocialReport methods
    - Add fallback to template-based generation when AI unavailable
    - Store tournaments in Supabase database
    - _Requirements: 5.1, 5.4, 5.5, 5.6, 8.1, 8.2_
  
  - [ ] 9.4 Implement tournament generation logic
    - Create lib/features/tournament/domain/usecases/generate_tournament.dart
    - Build Gemini prompt for tournament structure generation
    - Parse AI response into Tournament model
    - Validate generated structure against properties
    - Implement template fallback for knockout/league formats
    - _Requirements: 5.1, 5.3, 5.4_
  
  - [ ] 9.5 Write unit tests for tournament generation
    - Test AI response parsing
    - Test template fallback
    - Test validation logic
    - _Requirements: 5.1, 5.5_
  
  - [ ] 9.6 Create TournamentController with Riverpod
    - Implement lib/features/tournament/presentation/controllers/tournament_controller.dart
    - Manage tournament creation flow
    - Handle match result updates
    - Manage tournament state (draft, scheduled, active, completed)
    - _Requirements: 6.1, 6.2, 6.4, 25.6_
  
  - [ ] 9.7 Build CreateTournamentScreen
    - Create lib/features/tournament/presentation/screens/create_tournament_screen.dart
    - Add tournament name input with validation (3-100 chars)
    - Add tournament type selector (knockout/league)
    - Add participant list builder (min 2, max 64)
    - Add sport selector
    - Add start date picker
    - Show AI generation progress
    - _Requirements: 5.1, 5.2, 19.6_
  
  - [ ] 9.8 Build TournamentBracketWidget
    - Create lib/features/tournament/presentation/widgets/tournament_bracket_widget.dart
    - Visualize knockout bracket with rounds
    - Show match status (scheduled, active, completed)
    - Display participant names and scores
    - Implement interactive match result entry
    - Add realtime updates via Supabase Realtime
    - _Requirements: 6.2, 6.3, 6.5, 6.6_
  
  - [ ] 9.9 Build TournamentDetailScreen
    - Create tournament_detail_screen.dart
    - Display tournament info and bracket
    - Show match schedule with dates
    - Allow match result submission for creator
    - Display AI-generated social reports for completed matches
    - _Requirements: 6.1, 6.5, 6.6, 6.7, 8.2_
  
  - [ ] 9.10 Write integration test for tournament creation flow
    - Test end-to-end tournament creation
    - Test match result updates
    - Test bracket visualization
    - _Requirements: 5.1, 6.1, 6.2_

- [ ] 10. Profile Management and User Stats
  - [ ] 10.1 Create UserProfile and UserStats models
    - Implement lib/features/profile/data/models/user_profile_model.dart
    - Implement lib/features/profile/data/models/user_stats_model.dart
    - Add GameStats model for per-game statistics
    - _Requirements: 2.1, 2.4, 2.5_
  
  - [ ] 10.2 Write property test for stats calculation
    - **Property 14: Total Games = Wins + Losses**
    - **Validates: Requirement 2.4**
  
  - [ ] 10.3 Create ProfileRepository interface and implementation
    - Define lib/features/profile/domain/repositories/profile_repository.dart
    - Implement lib/features/profile/data/repositories/profile_repository_impl.dart
    - Implement getProfile, updateProfile, uploadAvatar methods
    - Implement getUserStats, getFriends, addFriend, removeFriend
    - Implement getSettings, updateSettings
    - _Requirements: 2.1, 2.2, 2.4, 2.5, 2.7, 4.1, 4.2, 4.3_
  
  - [ ] 10.4 Create ProfileController with Riverpod
    - Implement lib/features/profile/presentation/controllers/profile_controller.dart
    - Manage profile state and updates
    - Handle avatar upload with compression
    - Calculate and cache statistics
    - _Requirements: 2.1, 2.2, 2.4_
  
  - [ ] 10.5 Build ProfileScreen
    - Create lib/features/profile/presentation/screens/profile_screen.dart
    - Display user info (avatar, username, bio)
    - Show statistics cards (games played, wins, tournaments)
    - Display game-specific stats for each game type
    - Show friends list with online status
    - Add edit profile button
    - _Requirements: 2.1, 2.4, 2.5, 2.6, 4.4, 4.5_
  
  - [ ] 10.6 Build EditProfileScreen
    - Create edit_profile_screen.dart
    - Add username input with validation (3-20 chars, unique)
    - Add bio input with character counter (max 500)
    - Add avatar picker with image compression (max 1MB, resize to 200x200)
    - Upload to Supabase Storage
    - _Requirements: 2.1, 2.2, 2.3, 15.1, 15.7, 19.2, 19.3_
  
  - [ ] 10.7 Build SettingsScreen
    - Create settings_screen.dart
    - Add voice control enable/disable toggle
    - Add notifications enable/disable toggle
    - Add sound and haptics toggles
    - Add theme mode selector
    - Persist settings to Supabase and sync across devices
    - _Requirements: 2.7, 7.7, 14.6, 23.7_
  
  - [ ] 10.8 Write unit tests for profile management
    - Test profile updates
    - Test avatar upload and compression
    - Test stats calculation
    - _Requirements: 2.1, 2.2, 2.4_

- [ ] 11. Checkpoint - Verify profile and tournament features
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 12. Flame Games Integration - Core Setup
  - [ ] 12.1 Create GameSession and GamePlayer models
    - Implement lib/features/games/data/models/game_session_model.dart
    - Implement lib/features/games/data/models/game_player_model.dart
    - Add GameType enum (carrom, pool, streetSoccer)
    - Add GameMode enum (single, multiplayer, challenge)
    - Add validation: Carrom 2-4 players, Pool/Soccer exactly 2 players
    - _Requirements: 9.1, 9.2, 9.3, 24.1_
  
  - [ ] 12.2 Write property tests for game session
    - **Property 8: Active Session Has Minimum Players**
    - **Property 9: Finished Session Has Winner**
    - **Property 10: Score Within Valid Range**
    - **Property 11: Actions Within Session Timeframe**
    - **Validates: Requirements 9.1, 9.2, 9.3, 9.5, 11.2, 11.4**
  
  - [ ] 12.3 Create GameRepository interface and implementation
    - Define lib/features/games/domain/repositories/game_repository.dart
    - Implement lib/features/games/data/repositories/game_repository_impl.dart
    - Implement createGameSession, joinGameSession methods
    - Implement getRealtimeGameState with Supabase Realtime
    - Implement sendGameAction, validateScore methods
    - Add session timeout logic (30 minutes in waiting state)
    - _Requirements: 9.1, 9.4, 9.5, 9.6, 10.1, 10.2, 11.1_
  
  - [ ] 12.4 Create Supabase Edge Function for score validation
    - Create supabase/functions/validate-score/index.ts
    - Implement validation logic: max possible score, realistic duration, action sequence
    - Add anti-cheat detection for suspicious patterns
    - Return validation result with reason
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5_
  
  - [ ] 12.5 Write unit tests for score validation
    - Test valid score acceptance
    - Test invalid score rejection
    - Test time constraint validation
    - _Requirements: 11.1, 11.2, 11.3_
  
  - [ ] 12.6 Create base FlameGame component
    - Implement lib/features/games/presentation/game_engine/base_game.dart
    - Extend FlameGame with common functionality
    - Add realtime sync integration
    - Implement 60 FPS target rendering
    - Add connection quality monitoring
    - Add pause/resume on disconnect
    - _Requirements: 10.1, 10.3, 10.4, 10.5, 10.6, 18.4_
  
  - [ ] 12.7 Write property tests for realtime sync
    - **Property 18: Eventual State Consistency**
    - **Property 19: Broadcast Delivery to All Subscribers**
    - **Property 20: Action Ordering by Timestamp**
    - **Validates: Requirements 10.1, 10.2, 10.3**

- [ ] 13. Flame Games - Carrom Implementation
  - [ ] 13.1 Create Carrom game components
    - Implement lib/features/games/presentation/game_engine/carrom/carrom_game.dart
    - Create CarromBoard, Striker, Coin components
    - Implement physics for striker and coin movement
    - Add collision detection using Flame's built-in physics
    - Implement turn-based logic (2-4 players)
    - _Requirements: 24.1, 24.4, 24.5_
  
  - [ ] 13.2 Implement Carrom game rules and scoring
    - Add pocket detection for coins
    - Implement scoring system (white=10, black=20, red=50)
    - Add foul detection and penalties
    - Validate moves and update game state
    - _Requirements: 24.1_
  
  - [ ] 13.3 Create Carrom UI overlay
    - Build game HUD with score display
    - Add power meter for striker shot
    - Add turn indicator
    - Add pause/quit buttons
    - _Requirements: 10.3_
  
  - [ ] 13.4 Write unit tests for Carrom game logic
    - Test scoring calculations
    - Test collision detection
    - Test turn management
    - _Requirements: 24.1_

- [ ] 14. Flame Games - 8-Ball Pool Implementation
  - [ ] 14.1 Create Pool game components
    - Implement lib/features/games/presentation/game_engine/pool/pool_game.dart
    - Create PoolTable, CueBall, ColoredBalls, Cue components
    - Implement realistic ball physics with friction and spin
    - Add collision detection for ball-to-ball and ball-to-cushion
    - Implement 2-player turn-based logic
    - _Requirements: 24.2, 24.4, 24.5_
  
  - [ ] 14.2 Implement Pool game rules and scoring
    - Add pocket detection for balls
    - Implement 8-ball rules (solids vs stripes)
    - Add foul detection (scratch, wrong ball first)
    - Validate moves and determine winner
    - _Requirements: 24.2_
  
  - [ ] 14.3 Create Pool UI overlay
    - Build game HUD with player indicators
    - Add cue aiming line with power meter
    - Add ball-in-hand indicator for fouls
    - Add game status messages
    - _Requirements: 10.3_
  
  - [ ] 14.4 Write unit tests for Pool game logic
    - Test ball physics
    - Test foul detection
    - Test win conditions
    - _Requirements: 24.2_

- [ ] 15. Flame Games - Street Soccer Implementation
  - [ ] 15.1 Create Street Soccer game components
    - Implement lib/features/games/presentation/game_engine/soccer/soccer_game.dart
    - Create SoccerField, Ball, Player components
    - Implement ball physics with realistic movement
    - Add player controls (movement, kick, tackle)
    - Implement 2-player real-time gameplay
    - _Requirements: 24.3, 24.4, 24.5_
  
  - [ ] 15.2 Implement Soccer game rules and scoring
    - Add goal detection
    - Implement timer (3 minute matches)
    - Add out-of-bounds detection
    - Determine winner by score at end
    - _Requirements: 24.3_
  
  - [ ] 15.3 Create Soccer UI overlay
    - Build game HUD with score and timer
    - Add virtual joystick for player control
    - Add kick/tackle buttons
    - Add celebration animations for goals
    - _Requirements: 10.3, 23.6_
  
  - [ ] 15.4 Write unit tests for Soccer game logic
    - Test goal detection
    - Test timer functionality
    - Test player controls
    - _Requirements: 24.3_

- [ ] 16. Checkpoint - Verify all games are playable
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 17. Game Hub and Session Management
  - [ ] 17.1 Create GameHubScreen
    - Build lib/features/games/presentation/screens/game_hub_screen.dart
    - Display three game cards (Carrom, Pool, Street Soccer) with glassmorphism
    - Show game descriptions and player counts
    - Add "Play Now" buttons for each game
    - Display recent game history
    - _Requirements: 9.1_
  
  - [ ] 17.2 Create GameLobbyScreen
    - Build game_lobby_screen.dart for session creation/joining
    - Add game mode selector (single, multiplayer, challenge)
    - Show waiting players list
    - Display session status (waiting, active)
    - Add "Start Game" button when minimum players joined
    - Implement realtime player join/leave updates
    - _Requirements: 9.1, 9.4, 9.5, 9.7_
  
  - [ ] 17.3 Create GameController with Riverpod
    - Implement lib/features/games/presentation/controllers/game_controller.dart
    - Manage game session lifecycle
    - Handle realtime game state updates
    - Manage player actions and synchronization
    - Handle disconnection and reconnection logic
    - _Requirements: 10.1, 10.2, 10.6, 10.7_
  
  - [ ] 17.4 Implement challenge system
    - Add challengeFriend method to GameRepository
    - Create challenge notification model
    - Implement challenge accept/decline flow
    - Create game session on challenge acceptance
    - _Requirements: 13.1, 13.2, 13.3, 13.4_
  
  - [ ] 17.5 Write integration test for game session flow
    - Test session creation and joining
    - Test realtime synchronization
    - Test disconnect/reconnect handling
    - _Requirements: 9.1, 10.1, 10.6_

- [ ] 18. Leaderboard System
  - [ ] 18.1 Create LeaderboardEntry model
    - Implement lib/features/games/data/models/leaderboard_entry_model.dart
    - Add fields: userId, username, avatarUrl, score, rank, gamesPlayed, wins
    - _Requirements: 12.5_
  
  - [ ] 18.2 Write property tests for leaderboard
    - **Property 12: Leaderboard Sorted Descending**
    - **Property 13: Rank Matches Position**
    - **Validates: Requirements 12.2, 12.3**
  
  - [ ] 18.3 Implement leaderboard queries in GameRepository
    - Add getLeaderboard method with game type and scope filters
    - Implement rank calculation logic
    - Add database indexes for performance
    - Support filtering by global, friends, weekly scopes
    - _Requirements: 12.1, 12.2, 12.4, 12.6_
  
  - [ ] 18.4 Create LeaderboardController with Riverpod
    - Implement lib/features/games/presentation/controllers/leaderboard_controller.dart
    - Manage leaderboard state for each game type
    - Handle scope filtering
    - Update on new high scores
    - _Requirements: 12.3, 12.7_
  
  - [ ] 18.5 Build LeaderboardScreen
    - Create lib/features/games/presentation/screens/leaderboard_screen.dart
    - Add game type tabs (Carrom, Pool, Street Soccer)
    - Add scope filter chips (Global, Friends, Weekly)
    - Display top 100 entries with rank, avatar, username, score
    - Highlight current user's entry
    - Add pull-to-refresh
    - _Requirements: 12.1, 12.2, 12.4, 12.5, 12.6_
  
  - [ ] 18.6 Write unit tests for leaderboard logic
    - Test rank calculation
    - Test sorting
    - Test filtering by scope
    - _Requirements: 12.2, 12.3_

- [ ] 19. Push Notifications with Firebase Cloud Messaging
  - [ ] 19.1 Create NotificationService
    - Implement lib/core/services/notification_service.dart
    - Initialize Firebase Messaging
    - Request notification permissions
    - Get and store device token
    - Handle foreground and background notifications
    - _Requirements: 14.1, 14.2, 14.3, 14.4, 14.5_
  
  - [ ] 19.2 Create NotificationMessage model
    - Implement lib/core/models/notification_message.dart
    - Add NotificationType enum (challenge, tournamentUpdate, friendRequest, matchResult, socialInteraction, gameInvite)
    - Parse notification payload
    - _Requirements: 14.1, 14.2, 14.3, 14.4, 14.5_
  
  - [ ] 19.3 Implement notification handling
    - Handle notification tap and navigate to relevant screen
    - Display local notifications for foreground messages
    - Subscribe to user-specific topic on login
    - Unsubscribe on logout
    - _Requirements: 14.7_
  
  - [ ] 19.4 Create Supabase Edge Function for sending notifications
    - Create supabase/functions/send-notification/index.ts
    - Integrate with Firebase Admin SDK
    - Send notifications for challenges, tournament updates, social interactions
    - _Requirements: 13.2, 14.1, 14.2, 14.3, 14.4_
  
  - [ ] 19.5 Implement notification preferences
    - Add notification settings to SettingsScreen
    - Respect user preferences when sending notifications
    - Allow granular control (challenges, tournaments, social, games)
    - _Requirements: 14.6_
  
  - [ ] 19.6 Write unit tests for notification handling
    - Test notification parsing
    - Test navigation routing
    - Test permission handling
    - _Requirements: 14.1, 14.7_

- [ ] 20. Checkpoint - Verify leaderboard and notifications
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 21. Offline Capability and Data Sync
  - [ ] 21.1 Create ConnectivityService
    - Implement lib/core/services/connectivity_service.dart
    - Monitor internet connection status using connectivity_plus
    - Provide stream of connectivity changes
    - _Requirements: 16.1, 16.6_
  
  - [ ] 21.2 Implement offline data caching
    - Set up Hive for local storage
    - Cache feed posts, profile data, tournament info
    - Implement cache expiration logic
    - Display cached data when offline
    - _Requirements: 16.2_
  
  - [ ] 21.3 Create action queue for offline operations
    - Implement lib/core/services/sync_service.dart
    - Queue user actions (like, comment, post) when offline
    - Store queued actions in Hive
    - Sync actions when connection restored with exponential backoff
    - Handle sync failures after 3 retries
    - _Requirements: 16.3, 16.4, 16.7_
  
  - [ ] 21.4 Add offline UI indicators
    - Create connection status banner widget
    - Show "connection lost" banner when offline
    - Show "connection restored" notification when back online
    - Disable realtime features (games, live updates) when offline
    - _Requirements: 16.1, 16.5, 16.6_
  
  - [ ] 21.5 Write integration test for offline/online transitions
    - Test offline data display
    - Test action queuing
    - Test sync on reconnection
    - _Requirements: 16.1, 16.3, 16.4_

- [ ] 22. Security Implementation
  - [ ] 22.1 Create Supabase RLS policies
    - Write SQL policies for users table (users can view/update own profile)
    - Write policies for posts table (anyone can view, users can create/update own)
    - Write policies for tournaments, matches, game_sessions tables
    - Write policies for realtime subscriptions
    - _Requirements: 17.3, 26.1, 26.3_
  
  - [ ] 22.2 Implement input validation and sanitization
    - Create lib/core/utils/validators.dart
    - Add email, username, URL, text length validators
    - Sanitize user inputs to prevent XSS
    - Validate on both client and server (Edge Functions)
    - _Requirements: 19.1, 19.2, 19.3, 19.4, 19.5, 19.6, 19.7_
  
  - [ ] 22.3 Implement rate limiting
    - Add rate limiting to Edge Functions
    - Limit login attempts (5 per 15 minutes per IP)
    - Limit post creation (10 per hour per user)
    - Limit friend requests (20 per day per user)
    - Limit game session creation (50 per hour per user)
    - Return appropriate error messages when exceeded
    - _Requirements: 1.7, 29.1, 29.2, 29.3, 29.4, 29.6_
  
  - [ ] 22.4 Implement session management
    - Add JWT token refresh logic
    - Handle session expiration (7 days inactivity)
    - Send security notification on new device login
    - Allow users to view and revoke active sessions
    - Invalidate all sessions on password change
    - Store tokens securely using flutter_secure_storage
    - _Requirements: 27.1, 27.2, 27.3, 27.4, 27.5, 27.6, 27.7_
  
  - [ ] 22.5 Write property tests for security
    - **Property 2: Protected Actions Require Auth**
    - **Property 26: Unauthenticated Operations Rejected**
    - **Property 27: Server-Side Score Validation**
    - **Property 28: Permission-Based Access**
    - **Validates: Requirements 17.3, 11.1, 26.1, 26.3**
  
  - [ ] 22.6 Write unit tests for validation
    - Test email validation
    - Test username validation
    - Test text sanitization
    - _Requirements: 19.1, 19.2, 19.3_

- [ ] 23. Performance Optimization
  - [ ] 23.1 Implement image optimization
    - Create lib/core/utils/image_helper.dart
    - Add image compression before upload (max 1MB)
    - Resize avatars to 200x200 pixels
    - Use CachedNetworkImage for all remote images
    - Implement lazy loading for feed images
    - Add shimmer placeholders during loading
    - _Requirements: 15.1, 15.2, 15.3, 15.5, 15.7, 18.2_
  
  - [ ] 23.2 Optimize database queries
    - Create database indexes for frequently queried fields
    - Add indexes: posts.created_at, posts.user_id, matches.tournament_id, leaderboard_entries(game_type, rank)
    - Use pagination for all list queries
    - Implement query result caching
    - _Requirements: 18.4_
  
  - [ ] 23.3 Optimize state management
    - Use Riverpod autoDispose for temporary providers
    - Implement select() to prevent unnecessary rebuilds
    - Add debouncing for user inputs (500ms)
    - Cache computed values
    - _Requirements: 18.6_
  
  - [ ] 23.4 Optimize game rendering
    - Implement object pooling for game objects
    - Use spatial hashing for collision detection
    - Limit particle effects to maintain 60 FPS
    - Use sprite sheets for optimized rendering
    - Monitor and log frame render times
    - _Requirements: 18.1, 18.4, 24.5, 24.6, 24.7_
  
  - [ ] 23.5 Implement realtime throttling
    - Throttle realtime updates to max 10 per second
    - Batch multiple state updates
    - Unsubscribe from channels when widgets disposed
    - _Requirements: 18.5_
  
  - [ ] 23.6 Write performance tests
    - Test frame render time < 16ms
    - Test feed load time < 2 seconds
    - Test memory usage < 200MB
    - _Requirements: 18.1, 18.2, 18.3_

- [ ] 24. Analytics and Monitoring
  - [ ] 24.1 Implement Firebase Analytics
    - Initialize Firebase Analytics
    - Track authentication events (login, signup, logout)
    - Track game session events (start, complete, duration)
    - Track tournament events (create, complete)
    - Track voice command usage and success rates
    - Track screen views and navigation
    - _Requirements: 21.1, 21.2, 21.3, 21.4, 21.6_
  
  - [ ] 24.2 Implement Firebase Crashlytics
    - Initialize Crashlytics
    - Log all errors and exceptions
    - Add custom keys for debugging context
    - Track non-fatal errors
    - _Requirements: 20.6, 21.5_
  
  - [ ] 24.3 Add analytics opt-out
    - Add analytics preference to settings
    - Respect user privacy settings
    - Disable tracking when opted out
    - _Requirements: 21.7_
  
  - [ ] 24.4 Write unit tests for analytics
    - Test event tracking
    - Test opt-out functionality
    - _Requirements: 21.1, 21.7_

- [ ] 25. Checkpoint - Verify security and performance
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 26. Localization and Accessibility
  - [ ] 26.1 Implement Persian localization
    - Set up flutter_localizations
    - Create lib/l10n/app_fa.arb with all Persian strings
    - Configure RTL layout support
    - Format dates using Persian calendar (intl package)
    - Use Persian numerals in UI
    - _Requirements: 22.1, 22.2, 22.3, 22.4_
  
  - [ ] 26.2 Add accessibility features
    - Add semantic labels to all interactive widgets
    - Ensure sufficient color contrast for text
    - Support screen readers
    - Add haptic feedback for interactions (when enabled)
    - Test with TalkBack/VoiceOver
    - _Requirements: 23.7_
  
  - [ ] 26.3 Write tests for localization
    - Test RTL layout rendering
    - Test Persian text display
    - Test date formatting
    - _Requirements: 22.1, 22.2, 22.3_

- [ ] 27. Friend Management
  - [ ] 27.1 Create Friend and Friendship models
    - Implement lib/features/profile/data/models/friend_model.dart
    - Implement lib/features/profile/data/models/friendship_model.dart
    - Add friendship status enum (pending, active)
    - _Requirements: 4.1, 4.2_
  
  - [ ] 27.2 Implement friend management in ProfileRepository
    - Add getFriends, addFriend, removeFriend methods
    - Implement friend request flow (send, accept, decline)
    - Add realtime online status updates
    - _Requirements: 4.1, 4.2, 4.3, 4.5_
  
  - [ ] 27.3 Create FriendsListScreen
    - Build lib/features/profile/presentation/screens/friends_list_screen.dart
    - Display friends with avatars and online status
    - Add search functionality
    - Show pending friend requests
    - Add "Challenge" button for each friend
    - _Requirements: 4.4, 4.5, 4.6_
  
  - [ ] 27.4 Create AddFriendScreen
    - Build add_friend_screen.dart with user search
    - Display search results with "Add Friend" buttons
    - Show pending request status
    - _Requirements: 4.1_
  
  - [ ] 27.5 Write unit tests for friend management
    - Test friend request flow
    - Test online status updates
    - _Requirements: 4.1, 4.2, 4.5_

- [ ] 28. Content Moderation
  - [ ] 28.1 Implement profanity filter
    - Create lib/core/utils/content_filter.dart
    - Add Persian profanity word list
    - Filter or flag inappropriate content in posts and comments
    - _Requirements: 26.1_
  
  - [ ] 28.2 Implement report system
    - Add report button to posts and comments
    - Create report model and repository
    - Store reports in database for admin review
    - Auto-hide content after multiple reports
    - _Requirements: 26.2, 26.3_
  
  - [ ] 28.3 Implement user blocking and muting
    - Add block/mute functionality to ProfileRepository
    - Hide blocked users' content from feed
    - Prevent blocked users from interacting
    - _Requirements: 26.6_
  
  - [ ] 28.4 Write unit tests for content moderation
    - Test profanity filtering
    - Test report creation
    - Test blocking functionality
    - _Requirements: 26.1, 26.2, 26.6_

- [ ] 29. Data Privacy and GDPR Compliance
  - [ ] 29.1 Implement data export
    - Create Supabase Edge Function for data export
    - Export all user data (profile, posts, stats) as JSON
    - Provide download link to user
    - _Requirements: 17.4_
  
  - [ ] 29.2 Implement account deletion
    - Add "Delete Account" option in settings
    - Show confirmation dialog with consequences
    - Create Edge Function to delete all user data
    - Cascade delete or nullify related records
    - Complete deletion within 30 days
    - _Requirements: 17.5, 28.2_
  
  - [ ] 29.3 Create privacy policy screen
    - Build privacy_policy_screen.dart
    - Display clear privacy policy in Persian
    - Explain data collection and usage
    - Link from settings and signup screens
    - _Requirements: 17.6_
  
  - [ ] 29.4 Write tests for data privacy
    - Test data export functionality
    - Test account deletion cascade
    - _Requirements: 17.4, 17.5_

- [ ] 30. Challenge System Integration
  - [ ] 30.1 Implement challenge tracking
    - Add challenge statistics to UserStats
    - Track challenge wins/losses separately
    - Display challenge stats in profile
    - _Requirements: 13.7_
  
  - [ ] 30.2 Create challenge post generation
    - Auto-create social feed post when challenge completes
    - Include game type, players, and result
    - Add celebratory animation for winner
    - _Requirements: 13.6_
  
  - [ ] 30.3 Implement challenge expiration
    - Auto-expire challenges after 24 hours
    - Notify challenger of expiration
    - Clean up expired challenges
    - _Requirements: 13.5_
  
  - [ ] 30.4 Write integration test for challenge flow
    - Test end-to-end challenge creation to completion
    - Test expiration logic
    - Test social post generation
    - _Requirements: 13.1, 13.2, 13.3, 13.5, 13.6_

- [ ] 31. Checkpoint - Verify all features integrated
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 32. Database Setup and Migrations
  - [ ] 32.1 Create Supabase database schema
    - Write SQL migration for users table with RLS policies
    - Write migration for posts, comments, post_likes tables
    - Write migration for tournaments, matches, tournament_participants tables
    - Write migration for game_sessions, game_players, game_actions tables
    - Write migration for leaderboard_entries table
    - Write migration for friendships table
    - Add all foreign key constraints and indexes
    - _Requirements: 28.1, 28.2, 28.3, 28.6_
  
  - [ ] 32.2 Create database indexes for performance
    - Add index on posts(created_at DESC)
    - Add index on posts(user_id)
    - Add index on matches(tournament_id)
    - Add index on leaderboard_entries(game_type, rank)
    - Add index on game_sessions(status)
    - _Requirements: 18.4_
  
  - [ ] 32.3 Set up Supabase Storage buckets
    - Create "avatars" bucket for user profile images
    - Create "posts" bucket for post images
    - Configure bucket policies for public read, authenticated write
    - _Requirements: 2.2, 15.6_
  
  - [ ] 32.4 Write tests for database integrity
    - **Property 22: Foreign Key Integrity**
    - **Property 23: Email Validation and Uniqueness**
    - **Validates: Requirements 28.1, 28.2, 28.3, 19.1**

- [ ] 33. Error Handling and Recovery
  - [ ] 33.1 Create centralized error handling
    - Implement lib/core/error/failures.dart with failure types
    - Create lib/core/error/error_handler.dart
    - Map exceptions to user-friendly Persian messages
    - Log errors to Crashlytics
    - _Requirements: 20.1, 20.6_
  
  - [ ] 33.2 Implement retry logic with exponential backoff
    - Create lib/core/utils/retry_helper.dart
    - Add exponential backoff for network requests
    - Configure max retry attempts (3)
    - _Requirements: 16.4, 20.3_
  
  - [ ] 33.3 Add error recovery UI
    - Create error dialog with retry and report options
    - Add "Report Issue" functionality
    - Provide troubleshooting guidance
    - _Requirements: 20.2, 20.3, 20.7_
  
  - [ ] 33.4 Implement AI service fallbacks
    - Add template-based tournament generation fallback
    - Use cached AI responses when service unavailable
    - Disable voice commands temporarily on AI failure
    - Show appropriate user messages
    - _Requirements: 20.4, 8.5_
  
  - [ ] 33.5 Implement game error handling
    - Handle score validation failures gracefully
    - Allow game continuation with previous score
    - Log incidents for review
    - Implement temporary ban after repeated failures
    - _Requirements: 20.5, 11.5, 11.6_
  
  - [ ] 33.6 Write tests for error handling
    - Test retry logic
    - Test fallback mechanisms
    - Test error message display
    - _Requirements: 20.1, 20.3, 20.4_

- [ ] 34. UI Polish and Micro-interactions
  - [ ] 34.1 Add micro-interactions to buttons
    - Implement scale animation on button press
    - Add ripple effects with neon colors
    - Add haptic feedback (when enabled)
    - _Requirements: 23.3, 23.7_
  
  - [ ] 34.2 Add loading animations
    - Create custom loading indicators with Lottie
    - Add shimmer effects for content loading
    - Add skeleton screens for feed and profiles
    - _Requirements: 15.3, 23.6_
  
  - [ ] 34.3 Add celebration animations
    - Create Lottie animations for achievements (new high score, tournament win)
    - Add confetti effect for game wins
    - Add trophy animation for tournament completion
    - _Requirements: 23.6_
  
  - [ ] 34.4 Implement smooth transitions
    - Add hero animations for profile avatars
    - Add page transitions with fade and slide
    - Add bottom sheet animations for comments
    - _Requirements: 23.5_
  
  - [ ] 34.5 Polish glassmorphism effects
    - Fine-tune blur and transparency values
    - Add subtle gradient overlays
    - Ensure readability on all backgrounds
    - _Requirements: 23.1_

- [ ] 35. Testing and Quality Assurance
  - [ ] 35.1 Run all unit tests
    - Execute flutter test
    - Verify 80%+ code coverage for business logic
    - Fix any failing tests
    - _Requirements: All_
  
  - [ ] 35.2 Run all property-based tests
    - Execute all property tests
    - Verify all correctness properties hold
    - Fix any property violations
    - _Requirements: All properties P1-P28_
  
  - [ ] 35.3 Run integration tests
    - Execute integration_test suite
    - Test all critical user flows end-to-end
    - Verify realtime features work correctly
    - _Requirements: All_
  
  - [ ] 35.4 Perform manual testing
    - Test on multiple Android devices (different screen sizes)
    - Test all game types for playability
    - Test voice control with Persian commands
    - Test offline/online transitions
    - Test notification delivery and navigation
    - _Requirements: All_
  
  - [ ] 35.5 Performance testing
    - Measure and verify frame rates (60 FPS target)
    - Measure and verify memory usage (< 200MB)
    - Measure and verify feed load times (< 2 seconds)
    - Profile and optimize bottlenecks
    - _Requirements: 18.1, 18.2, 18.3, 18.4_
  
  - [ ] 35.6 Security testing
    - Verify RLS policies prevent unauthorized access
    - Test rate limiting enforcement
    - Test input validation and sanitization
    - Verify score validation prevents cheating
    - _Requirements: 17.3, 29.1-29.6, 11.1-11.6_

- [ ] 36. Final Integration and Wiring
  - [ ] 36.1 Wire all features together
    - Ensure all navigation flows work correctly
    - Verify all Riverpod providers are properly scoped
    - Test cross-feature interactions (e.g., tournament → social post)
    - Verify realtime subscriptions are properly managed
    - _Requirements: All_
  
  - [ ] 36.2 Configure production environment
    - Set up production Supabase project
    - Configure production Firebase project
    - Set up production Gemini API key
    - Update .env for production
    - _Requirements: All_
  
  - [ ] 36.3 Optimize build configuration
    - Enable code obfuscation for release builds
    - Configure ProGuard rules for Android
    - Minimize APK size
    - Test release build thoroughly
    - _Requirements: 17.2_
  
  - [ ] 36.4 Create app icons and splash screens
    - Design and add app icon for all densities
    - Create adaptive icon for Android
    - Configure splash screen with branding
    - _Requirements: 23.1_
  
  - [ ] 36.5 Prepare for deployment
    - Update version number and build number
    - Generate signed APK/AAB
    - Prepare Play Store listing (screenshots, description)
    - Create privacy policy and terms of service
    - _Requirements: All_

- [ ] 37. Final Checkpoint - Production Ready
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional testing tasks and can be skipped for faster MVP delivery
- Each task references specific requirements for traceability
- Property-based tests validate universal correctness properties from the design document
- Unit tests validate specific examples and edge cases
- Integration tests verify end-to-end user flows
- Checkpoints ensure incremental validation at reasonable breaks
- The implementation uses Dart/Flutter as specified in the design document
- All code should follow Clean Architecture principles with Feature-First structure
- Riverpod is used for state management throughout the application
- Supabase provides backend services (database, auth, realtime, storage)
- Firebase is used only for FCM notifications and analytics
- Gemini AI powers tournament generation and voice control features
- Flame engine handles all three multiplayer games with realtime synchronization

