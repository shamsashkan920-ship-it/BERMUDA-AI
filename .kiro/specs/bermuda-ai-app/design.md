# Design Document: BERMUDA AI - اپلیکیشن اندرویدی

## Overview

BERMUDA AI یک اپلیکیشن Flutter پیشرفته است که ترکیبی از شبکه اجتماعی ورزشی، مدیریت هوشمند تورنمنت با AI و Game Hub را ارائه می‌دهد. این اپلیکیشن از Gemini AI برای ساخت و مدیریت تورنمنت‌ها، کنترل صوتی با wake word "برمودا"، و سه مینی‌گیم realtime multiplayer (Carrom، 8-Ball Pool، Street Soccer) استفاده می‌کند. Backend اصلی بر پایه Supabase (PostgreSQL + Auth + Realtime + Storage) و Firebase فقط برای FCM و Analytics است.

هدف اصلی ایجاد یک تجربه کاربری ultra-modern با glassmorphism، گرادینت‌های نئونی، micro-interactions و AI-powered features است که کاربران بتوانند تورنمنت‌های ورزشی خود را به صورت هوشمند مدیریت کنند، با دوستان چالش کنند و در مینی‌گیم‌ها شرکت نمایند.

## Architecture

معماری کلی اپلیکیشن بر اساس Clean Architecture و Feature-First structure طراحی شده است:

```mermaid
graph TB
    subgraph "Presentation Layer"
        UI[UI Widgets]
        Screens[Feature Screens]
        Controllers[Riverpod Controllers]
    end
    
    subgraph "Domain Layer"
        UseCases[Use Cases]
        Entities[Domain Entities]
        Repos[Repository Interfaces]
    end
    
    subgraph "Data Layer"
        RepoImpl[Repository Implementations]
        DataSources[Data Sources]
        Models[Data Models]
    end
    
    subgraph "External Services"
        Supabase[(Supabase Backend)]
        Firebase[Firebase FCM/Analytics]
        Gemini[Gemini AI API]
        STT[Speech-to-Text]
        TTS[Text-to-Speech]
    end
    
    UI --> Controllers
    Screens --> Controllers
    Controllers --> UseCases
    UseCases --> Repos
    Repos --> RepoImpl
    RepoImpl --> DataSources
    DataSources --> Supabase
    DataSources --> Firebase
    DataSources --> Gemini
    DataSources --> STT
    DataSources --> TTS
```


### System Architecture Diagram

```mermaid
graph LR
    subgraph "Flutter App"
        Auth[Auth Module]
        Social[Social Feed]
        Tournament[Tournament Manager]
        AIMaster[AI Master + Voice]
        Games[Game Hub - Flame]
        Profile[Profile]
    end
    
    subgraph "Backend Services"
        SupaAuth[Supabase Auth]
        SupaDB[(Supabase PostgreSQL)]
        SupaRT[Supabase Realtime]
        SupaStorage[Supabase Storage]
        SupaEdge[Supabase Edge Functions]
        FCM[Firebase Cloud Messaging]
        Analytics[Firebase Analytics]
    end
    
    subgraph "AI Services"
        GeminiAPI[Gemini AI API]
        STTService[Speech-to-Text]
        TTSService[Text-to-Speech]
    end
    
    Auth --> SupaAuth
    Social --> SupaDB
    Social --> SupaRT
    Tournament --> SupaDB
    Tournament --> SupaEdge
    AIMaster --> GeminiAPI
    AIMaster --> STTService
    AIMaster --> TTSService
    Games --> SupaDB
    Games --> SupaRT
    Profile --> SupaDB
    Profile --> SupaStorage
    
    SupaEdge --> FCM
    Auth --> Analytics
    Games --> Analytics

```

### Main User Flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Supabase
    participant Gemini
    participant FlameEngine
    
    User->>App: Launch App
    App->>Supabase: Check Auth Session
    Supabase-->>App: Session Valid/Invalid
    
    alt Not Authenticated
        App->>User: Show Login Screen
        User->>App: Login/Signup
        App->>Supabase: Authenticate
        Supabase-->>App: Auth Token
    end
    
    App->>User: Show Home/Social Feed
    
    alt Voice Command
        User->>App: Say "برمودا"
        App->>App: Wake Word Detected
        User->>App: Voice Command
        App->>Gemini: Process Command
        Gemini-->>App: AI Response
        App->>User: Execute Action + TTS Response
    end
    
    alt Create Tournament
        User->>App: Request Tournament
        App->>Gemini: Generate Tournament Structure
        Gemini-->>App: Tournament Data
        App->>Supabase: Save Tournament
        Supabase-->>App: Tournament ID
        App->>User: Show Tournament Bracket
    end
    
    alt Play Game
        User->>App: Select Game
        App->>FlameEngine: Initialize Game
        FlameEngine->>Supabase: Connect Realtime
        User->>FlameEngine: Play Game
        FlameEngine->>Supabase: Update Score (Server Validation)
        Supabase-->>App: Validated Score
        App->>User: Update Leaderboard
    end

```

## Components and Interfaces

### Component 1: Authentication Module

**Purpose**: مدیریت احراز هویت کاربران از طریق Supabase Auth با پشتیبانی از email/password و Google Sign-In

**Interface**:
```dart
abstract class AuthRepository {
  Future<AuthResult> signInWithEmail(String email, String password);
  Future<AuthResult> signUpWithEmail(String email, String password, String username);
  Future<AuthResult> signInWithGoogle();
  Future<void> signOut();
  Stream<AuthState> get authStateChanges;
  Future<User?> getCurrentUser();
  Future<void> resetPassword(String email);
}

class AuthResult {
  final bool success;
  final User? user;
  final String? errorMessage;
}

class User {
  final String id;
  final String email;
  final String username;
  final String? avatarUrl;
  final DateTime createdAt;
}
```

**Responsibilities**:
- مدیریت session کاربر
- ارتباط با Supabase Auth
- مدیریت Google Sign-In flow
- نگهداری state احراز هویت
- مدیریت خطاهای authentication



### Component 2: Social Feed Module

**Purpose**: مدیریت پست‌ها، کامنت‌ها، لایک‌ها و چالش‌های اجتماعی با realtime updates

**Interface**:
```dart
abstract class SocialRepository {
  Stream<List<Post>> getRealtimeFeed({int limit = 20, int offset = 0});
  Future<Post> createPost(CreatePostDto dto);
  Future<void> likePost(String postId);
  Future<void> unlikePost(String postId);
  Future<List<Comment>> getComments(String postId);
  Future<Comment> addComment(String postId, String content);
  Future<void> sharePost(String postId);
  Future<void> challengeFriend(String friendId, String gameType);
}

class Post {
  final String id;
  final String userId;
  final String username;
  final String? avatarUrl;
  final String content;
  final String? imageUrl;
  final int likesCount;
  final int commentsCount;
  final int sharesCount;
  final bool isLikedByCurrentUser;
  final DateTime createdAt;
  final PostType type; // normal, tournament_result, challenge
}

class Comment {
  final String id;
  final String postId;
  final String userId;
  final String username;
  final String content;
  final DateTime createdAt;
}

class CreatePostDto {
  final String content;
  final String? imageUrl;
  final PostType type;
  final Map<String, dynamic>? metadata;
}
```

**Responsibilities**:
- مدیریت infinite scroll pagination
- Realtime subscription به تغییرات feed
- مدیریت interactions (like, comment, share)
- ارسال چالش به دوستان
- Cache management برای بهبود performance



### Component 3: AI Tournament Master

**Purpose**: استفاده از Gemini AI برای ساخت، مدیریت و پیش‌بینی تورنمنت‌ها با قابلیت voice control

**Interface**:
```dart
abstract class AITournamentRepository {
  Future<TournamentStructure> generateTournament(TournamentRequest request);
  Future<String> predictWinner(String tournamentId);
  Future<String> generateSocialReport(String matchId);
  Stream<String> chatWithAI(String message);
  Future<void> updateMatchResult(String matchId, MatchResult result);
  Future<TournamentBracket> getTournamentBracket(String tournamentId);
}

abstract class VoiceControlService {
  Stream<String> get wakeWordStream;
  Future<void> startListening();
  Future<void> stopListening();
  Future<String> recognizeSpeech();
  Future<void> speak(String text, {String locale = 'fa-IR'});
  Future<VoiceCommand> parseVoiceCommand(String transcript);
}

class TournamentRequest {
  final String name;
  final TournamentType type; // knockout, league
  final List<String> participants;
  final String sport;
  final DateTime? startDate;
  final Map<String, dynamic>? aiPreferences;
}

class TournamentStructure {
  final String id;
  final String name;
  final TournamentType type;
  final List<Match> matches;
  final Map<String, dynamic> schedule;
  final String aiReasoning;
}

class Match {
  final String id;
  final String tournamentId;
  final String participant1Id;
  final String participant2Id;
  final int? score1;
  final int? score2;
  final String? winnerId;
  final MatchStatus status;
  final DateTime scheduledAt;
  final int round;
}

class VoiceCommand {
  final VoiceCommandType type;
  final Map<String, dynamic> parameters;
}

enum VoiceCommandType {
  createTournament,
  showResults,
  challengeFriend,
  playGame,
  showLeaderboard,
  unknown
}
```

**Responsibilities**:
- ارتباط با Gemini AI API
- پردازش دستورات صوتی
- تشخیص wake word "برمودا"
- تولید ساختار تورنمنت
- پیش‌بینی برنده بر اساس آمار
- تولید گزارش‌های طنز اجتماعی
- مدیریت TTS و STT



### Component 4: Game Hub (Flame Engine)

**Purpose**: مدیریت سه مینی‌گیم (Carrom، 8-Ball Pool، Street Soccer) با realtime multiplayer و leaderboard

**Interface**:
```dart
abstract class GameRepository {
  Future<GameSession> createGameSession(GameType type, GameMode mode);
  Future<void> joinGameSession(String sessionId);
  Stream<GameState> getRealtimeGameState(String sessionId);
  Future<void> sendGameAction(String sessionId, GameAction action);
  Future<ScoreValidationResult> validateScore(String sessionId, int score);
  Future<List<LeaderboardEntry>> getLeaderboard(GameType type, LeaderboardScope scope);
  Future<void> challengeFriend(String friendId, GameType gameType);
}

abstract class FlameGameComponent {
  void initialize(GameConfig config);
  void handleInput(InputEvent event);
  void update(double dt);
  void render(Canvas canvas);
  void dispose();
}

class GameSession {
  final String id;
  final GameType type;
  final GameMode mode;
  final List<String> playerIds;
  final GameStatus status;
  final DateTime createdAt;
  final Map<String, dynamic> gameData;
}

class GameState {
  final String sessionId;
  final Map<String, PlayerState> players;
  final Map<String, dynamic> gameObjects;
  final int currentTurn;
  final GameStatus status;
}

class GameAction {
  final String playerId;
  final GameActionType type;
  final Map<String, dynamic> data;
  final DateTime timestamp;
}

class ScoreValidationResult {
  final bool isValid;
  final int validatedScore;
  final String? reason;
}

class LeaderboardEntry {
  final String userId;
  final String username;
  final String? avatarUrl;
  final int score;
  final int rank;
  final int gamesPlayed;
  final int wins;
}

enum GameType { carrom, pool, streetSoccer }
enum GameMode { single, multiplayer, challenge }
enum GameStatus { waiting, active, paused, finished }
```

**Responsibilities**:
- مدیریت game sessions
- Realtime synchronization بین بازیکنان
- Server-side score validation
- مدیریت leaderboard
- ارتباط با Flame engine
- مدیریت physics و collision detection
- مدیریت چالش‌های دوستانه



### Component 5: Profile Management

**Purpose**: مدیریت پروفایل کاربر، آمار، دوستان و تنظیمات

**Interface**:
```dart
abstract class ProfileRepository {
  Future<UserProfile> getProfile(String userId);
  Future<UserProfile> updateProfile(UpdateProfileDto dto);
  Future<String> uploadAvatar(File imageFile);
  Future<UserStats> getUserStats(String userId);
  Future<List<Friend>> getFriends(String userId);
  Future<void> addFriend(String friendId);
  Future<void> removeFriend(String friendId);
  Future<UserSettings> getSettings();
  Future<void> updateSettings(UserSettings settings);
}

class UserProfile {
  final String id;
  final String username;
  final String email;
  final String? avatarUrl;
  final String? bio;
  final DateTime createdAt;
  final UserStats stats;
}

class UserStats {
  final int totalGamesPlayed;
  final int totalWins;
  final int totalLosses;
  final Map<GameType, GameStats> gameStats;
  final int tournamentsCreated;
  final int tournamentsWon;
  final int friendsCount;
  final int postsCount;
  final int challengesWon;
}

class GameStats {
  final int gamesPlayed;
  final int wins;
  final int losses;
  final int highScore;
  final int currentRank;
}

class Friend {
  final String id;
  final String username;
  final String? avatarUrl;
  final bool isOnline;
  final DateTime? lastSeen;
}

class UserSettings {
  final bool voiceControlEnabled;
  final String voiceLanguage;
  final bool notificationsEnabled;
  final bool soundEnabled;
  final bool hapticsEnabled;
  final ThemeMode themeMode;
  final String preferredGameMode;
}

class UpdateProfileDto {
  final String? username;
  final String? bio;
  final String? avatarUrl;
}
```

**Responsibilities**:
- مدیریت اطلاعات پروفایل
- آپلود و مدیریت تصاویر
- محاسبه و نمایش آمار
- مدیریت لیست دوستان
- مدیریت تنظیمات کاربر
- Sync تنظیمات با backend



### Component 6: Notification Service

**Purpose**: مدیریت push notifications از طریق Firebase Cloud Messaging

**Interface**:
```dart
abstract class NotificationService {
  Future<void> initialize();
  Future<String?> getDeviceToken();
  Future<void> subscribeToTopic(String topic);
  Future<void> unsubscribeFromTopic(String topic);
  Stream<NotificationMessage> get onMessageReceived;
  Future<void> handleNotificationTap(NotificationMessage message);
  Future<void> showLocalNotification(LocalNotification notification);
}

class NotificationMessage {
  final String id;
  final String title;
  final String body;
  final NotificationType type;
  final Map<String, dynamic> data;
  final DateTime receivedAt;
}

enum NotificationType {
  challenge,
  tournamentUpdate,
  friendRequest,
  matchResult,
  socialInteraction,
  gameInvite
}

class LocalNotification {
  final String title;
  final String body;
  final String? imageUrl;
  final Map<String, dynamic>? payload;
}
```

**Responsibilities**:
- دریافت و نمایش push notifications
- مدیریت device token
- Subscribe/unsubscribe به topics
- مدیریت local notifications
- Navigation به صفحه مناسب پس از tap



## Data Models

### Database Schema (Supabase PostgreSQL)

```mermaid
erDiagram
    users ||--o{ posts : creates
    users ||--o{ comments : writes
    users ||--o{ tournaments : creates
    users ||--o{ game_sessions : plays
    users ||--o{ friendships : has
    users ||--o{ leaderboard_entries : has
    
    posts ||--o{ comments : has
    posts ||--o{ post_likes : has
    
    tournaments ||--o{ matches : contains
    tournaments ||--o{ tournament_participants : has
    
    game_sessions ||--o{ game_actions : contains
    game_sessions ||--o{ game_players : has
    
    users {
        uuid id PK
        string email UK
        string username UK
        string avatar_url
        string bio
        jsonb settings
        timestamp created_at
        timestamp updated_at
    }
    
    posts {
        uuid id PK
        uuid user_id FK
        string content
        string image_url
        string type
        jsonb metadata
        int likes_count
        int comments_count
        int shares_count
        timestamp created_at
    }
    
    comments {
        uuid id PK
        uuid post_id FK
        uuid user_id FK
        string content
        timestamp created_at
    }
    
    post_likes {
        uuid id PK
        uuid post_id FK
        uuid user_id FK
        timestamp created_at
    }
    
    tournaments {
        uuid id PK
        uuid creator_id FK
        string name
        string type
        string sport
        jsonb structure
        jsonb schedule
        string status
        timestamp start_date
        timestamp created_at
    }
    
    matches {
        uuid id PK
        uuid tournament_id FK
        uuid participant1_id FK
        uuid participant2_id FK
        int score1
        int score2
        uuid winner_id FK
        string status
        int round
        timestamp scheduled_at
        timestamp completed_at
    }
    
    tournament_participants {
        uuid id PK
        uuid tournament_id FK
        uuid user_id FK
        int seed
        jsonb stats
    }
    
    game_sessions {
        uuid id PK
        string game_type
        string game_mode
        string status
        jsonb game_data
        timestamp created_at
        timestamp finished_at
    }
    
    game_players {
        uuid id PK
        uuid session_id FK
        uuid user_id FK
        int score
        jsonb player_data
        timestamp joined_at
    }
    
    game_actions {
        uuid id PK
        uuid session_id FK
        uuid user_id FK
        string action_type
        jsonb action_data
        timestamp created_at
    }
    
    leaderboard_entries {
        uuid id PK
        uuid user_id FK
        string game_type
        int score
        int rank
        int games_played
        int wins
        int losses
        timestamp updated_at
    }
    
    friendships {
        uuid id PK
        uuid user_id FK
        uuid friend_id FK
        string status
        timestamp created_at
    }
```



### Model 1: User

```dart
class User {
  final String id;
  final String email;
  final String username;
  final String? avatarUrl;
  final String? bio;
  final UserSettings settings;
  final DateTime createdAt;
  final DateTime updatedAt;
  
  User({
    required this.id,
    required this.email,
    required this.username,
    this.avatarUrl,
    this.bio,
    required this.settings,
    required this.createdAt,
    required this.updatedAt,
  });
  
  factory User.fromJson(Map<String, dynamic> json);
  Map<String, dynamic> toJson();
}
```

**Validation Rules**:
- `email` باید فرمت معتبر email داشته باشد
- `username` باید unique، بین 3-20 کاراکتر و فقط حروف، اعداد و underscore باشد
- `avatarUrl` باید URL معتبر باشد (اختیاری)
- `bio` حداکثر 500 کاراکتر

### Model 2: Tournament

```dart
class Tournament {
  final String id;
  final String creatorId;
  final String name;
  final TournamentType type;
  final String sport;
  final TournamentStructure structure;
  final Map<String, dynamic> schedule;
  final TournamentStatus status;
  final DateTime startDate;
  final DateTime createdAt;
  final List<TournamentParticipant> participants;
  
  Tournament({
    required this.id,
    required this.creatorId,
    required this.name,
    required this.type,
    required this.sport,
    required this.structure,
    required this.schedule,
    required this.status,
    required this.startDate,
    required this.createdAt,
    required this.participants,
  });
  
  factory Tournament.fromJson(Map<String, dynamic> json);
  Map<String, dynamic> toJson();
}

enum TournamentType { knockout, league, roundRobin }
enum TournamentStatus { draft, scheduled, active, completed, cancelled }
```

**Validation Rules**:
- `name` باید بین 3-100 کاراکتر باشد
- `participants` حداقل 2 نفر و حداکثر 64 نفر
- برای knockout: تعداد شرکت‌کنندگان باید توان 2 باشد (4, 8, 16, 32, 64)
- `startDate` نباید در گذشته باشد
- `sport` باید از لیست ورزش‌های پشتیبانی شده باشد



### Model 3: GameSession

```dart
class GameSession {
  final String id;
  final GameType type;
  final GameMode mode;
  final GameStatus status;
  final Map<String, dynamic> gameData;
  final DateTime createdAt;
  final DateTime? finishedAt;
  final List<GamePlayer> players;
  
  GameSession({
    required this.id,
    required this.type,
    required this.mode,
    required this.status,
    required this.gameData,
    required this.createdAt,
    this.finishedAt,
    required this.players,
  });
  
  factory GameSession.fromJson(Map<String, dynamic> json);
  Map<String, dynamic> toJson();
}

class GamePlayer {
  final String id;
  final String sessionId;
  final String userId;
  final String username;
  final String? avatarUrl;
  final int score;
  final Map<String, dynamic> playerData;
  final DateTime joinedAt;
  
  GamePlayer({
    required this.id,
    required this.sessionId,
    required this.userId,
    required this.username,
    this.avatarUrl,
    required this.score,
    required this.playerData,
    required this.joinedAt,
  });
  
  factory GamePlayer.fromJson(Map<String, dynamic> json);
  Map<String, dynamic> toJson();
}
```

**Validation Rules**:
- Carrom: حداقل 2، حداکثر 4 بازیکن
- Pool: دقیقاً 2 بازیکن
- Street Soccer: دقیقاً 2 بازیکن
- `score` باید non-negative باشد
- `gameData` باید شامل فیلدهای مورد نیاز هر بازی باشد
- Session نمی‌تواند بیش از 30 دقیقه در حالت waiting باقی بماند

### Model 4: Post

```dart
class Post {
  final String id;
  final String userId;
  final String username;
  final String? avatarUrl;
  final String content;
  final String? imageUrl;
  final PostType type;
  final Map<String, dynamic>? metadata;
  final int likesCount;
  final int commentsCount;
  final int sharesCount;
  final bool isLikedByCurrentUser;
  final DateTime createdAt;
  
  Post({
    required this.id,
    required this.userId,
    required this.username,
    this.avatarUrl,
    required this.content,
    this.imageUrl,
    required this.type,
    this.metadata,
    required this.likesCount,
    required this.commentsCount,
    required this.sharesCount,
    required this.isLikedByCurrentUser,
    required this.createdAt,
  });
  
  factory Post.fromJson(Map<String, dynamic> json);
  Map<String, dynamic> toJson();
}

enum PostType { normal, tournamentResult, challenge, gameResult }
```

**Validation Rules**:
- `content` حداقل 1 و حداکثر 2000 کاراکتر
- `imageUrl` باید URL معتبر باشد (اختیاری)
- برای `type = tournamentResult`: metadata باید شامل tournamentId باشد
- برای `type = challenge`: metadata باید شامل challengedUserId و gameType باشد



## Error Handling

### Error Scenario 1: Authentication Failure

**Condition**: کاربر نمی‌تواند login کند یا session منقضی شده است

**Response**: 
- نمایش پیام خطای مناسب به زبان فارسی
- Log خطا در Firebase Crashlytics
- Redirect به صفحه login
- پاک کردن local cache

**Recovery**:
- ارائه گزینه "تلاش مجدد"
- ارائه گزینه "بازیابی رمز عبور"
- نمایش راهنمای troubleshooting

### Error Scenario 2: Network Connection Lost

**Condition**: اتصال اینترنت قطع می‌شود در حین بازی یا استفاده از اپلیکیشن

**Response**:
- نمایش banner "اتصال اینترنت قطع شد"
- Pause کردن بازی‌های realtime
- Queue کردن actions برای ارسال بعدی
- نمایش cached data

**Recovery**:
- Auto-retry با exponential backoff
- Sync کردن pending actions پس از reconnect
- Resume کردن بازی یا session
- نمایش notification "اتصال برقرار شد"

### Error Scenario 3: AI Service Unavailable

**Condition**: Gemini API در دسترس نیست یا rate limit رسیده است

**Response**:
- نمایش پیام "سرویس هوش مصنوعی موقتاً در دسترس نیست"
- Fallback به template-based tournament generation
- Disable کردن موقت voice commands
- Log خطا برای monitoring

**Recovery**:
- Retry با delay
- استفاده از cached AI responses برای queries مشابه
- ارائه گزینه manual tournament creation
- Notification به کاربر وقتی سرویس برگشت

### Error Scenario 4: Game Score Validation Failed

**Condition**: Server تشخیص می‌دهد که score ارسالی معتبر نیست (احتمال cheating)

**Response**:
- Reject کردن score
- نمایش پیام "خطا در ثبت امتیاز"
- Log incident برای review
- در صورت تکرار: temporary ban از leaderboard

**Recovery**:
- اجازه ادامه بازی با score قبلی
- ارسال report به admin panel
- در صورت false positive: manual review و restore

### Error Scenario 5: Realtime Sync Conflict

**Condition**: دو بازیکن همزمان action ارسال می‌کنند که conflict دارد

**Response**:
- Server تعیین می‌کند کدام action اولویت دارد (based on timestamp)
- Broadcast کردن resolved state به همه clients
- نمایش smooth animation برای state change

**Recovery**:
- Clients به resolved state sync می‌شوند
- در صورت desync شدید: force refresh game state
- Log conflict برای بهبود conflict resolution logic



## Testing Strategy

### Unit Testing Approach

**Framework**: flutter_test package

**Coverage Goals**: حداقل 80% code coverage برای business logic

**Key Test Areas**:

1. **Repository Tests**:
   - Mock کردن Supabase client
   - تست CRUD operations
   - تست error handling
   - تست data transformation (fromJson/toJson)

2. **Use Case Tests**:
   - تست business logic
   - تست validation rules
   - تست edge cases
   - Mock کردن repositories

3. **Model Tests**:
   - تست serialization/deserialization
   - تست validation methods
   - تست computed properties

4. **Controller Tests (Riverpod)**:
   - تست state management
   - تست async operations
   - تست error states
   - Mock کردن dependencies

**Example Test Structure**:
```dart
group('AuthRepository', () {
  late MockSupabaseClient mockClient;
  late AuthRepository repository;
  
  setUp(() {
    mockClient = MockSupabaseClient();
    repository = AuthRepositoryImpl(mockClient);
  });
  
  test('signInWithEmail returns success on valid credentials', () async {
    // Arrange
    when(mockClient.auth.signInWithPassword(...))
        .thenAnswer((_) async => AuthResponse(...));
    
    // Act
    final result = await repository.signInWithEmail('test@test.com', 'password');
    
    // Assert
    expect(result.success, true);
    expect(result.user, isNotNull);
  });
  
  test('signInWithEmail returns error on invalid credentials', () async {
    // Arrange
    when(mockClient.auth.signInWithPassword(...))
        .thenThrow(AuthException('Invalid credentials'));
    
    // Act
    final result = await repository.signInWithEmail('test@test.com', 'wrong');
    
    // Assert
    expect(result.success, false);
    expect(result.errorMessage, isNotNull);
  });
});
```



### Property-Based Testing Approach

**Property Test Library**: dart_check (QuickCheck-style property testing for Dart)

**Key Properties to Test**:

1. **Tournament Generation Properties**:
   - Property: برای هر تورنمنت knockout با n شرکت‌کننده (که n توان 2 است)، تعداد مسابقات باید n-1 باشد
   - Property: هر شرکت‌کننده حداکثر یک بار در هر round بازی می‌کند
   - Property: برنده هر مسابقه باید یکی از دو شرکت‌کننده آن مسابقه باشد

2. **Score Validation Properties**:
   - Property: score معتبر همیشه non-negative است
   - Property: مجموع scores در یک game session باید با game rules سازگار باشد
   - Property: leaderboard همیشه sorted است (descending by score)

3. **Realtime Sync Properties**:
   - Property: پس از هر action، همه clients باید به یک state برسند
   - Property: order of actions باید با timestamps سازگار باشد
   - Property: هیچ action نباید lost شود

4. **Data Serialization Properties**:
   - Property: برای هر model، `fromJson(toJson(model)) == model`
   - Property: serialization باید deterministic باشد

**Example Property Test**:
```dart
import 'package:dart_check/dart_check.dart';

void main() {
  group('Tournament Properties', () {
    test('knockout tournament has n-1 matches for n participants', () {
      forAll(
        'participants count is power of 2',
        powerOfTwo(min: 2, max: 6), // generates 4, 8, 16, 32, 64
        (int participantsCount) {
          // Arrange
          final participants = List.generate(
            participantsCount,
            (i) => 'player_$i',
          );
          
          // Act
          final tournament = TournamentGenerator.generateKnockout(
            participants: participants,
          );
          
          // Assert
          expect(
            tournament.matches.length,
            equals(participantsCount - 1),
            reason: 'Knockout tournament with $participantsCount participants '
                    'should have ${participantsCount - 1} matches',
          );
        },
      );
    });
    
    test('every participant plays exactly once per round', () {
      forAll(
        'tournament structure',
        tournamentGenerator(),
        (Tournament tournament) {
          for (int round = 1; round <= tournament.totalRounds; round++) {
            final roundMatches = tournament.matches
                .where((m) => m.round == round)
                .toList();
            
            final participants = <String>{};
            for (final match in roundMatches) {
              expect(
                participants.contains(match.participant1Id),
                false,
                reason: 'Participant ${match.participant1Id} plays multiple times in round $round',
              );
              expect(
                participants.contains(match.participant2Id),
                false,
                reason: 'Participant ${match.participant2Id} plays multiple times in round $round',
              );
              
              participants.add(match.participant1Id);
              participants.add(match.participant2Id);
            }
          }
        },
      );
    });
  });
}
```



### Integration Testing Approach

**Framework**: flutter_test + integration_test package

**Test Scenarios**:

1. **End-to-End User Flows**:
   - Complete authentication flow (signup → login → logout)
   - Create tournament → add participants → start tournament → update results
   - Play game → submit score → verify leaderboard update
   - Create post → like → comment → share

2. **Realtime Features**:
   - Multiple clients connecting to same game session
   - Realtime feed updates
   - Live tournament bracket updates
   - Multiplayer game synchronization

3. **Voice Control Integration**:
   - Wake word detection → voice command → AI response → action execution
   - TTS playback
   - Error handling در voice flow

4. **Offline/Online Transitions**:
   - Go offline → queue actions → go online → verify sync
   - Cached data display
   - Conflict resolution

**Test Environment**:
- استفاده از Supabase test project
- Mock کردن Gemini API برای consistency
- استفاده از test users و test data

**Example Integration Test**:
```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  
  group('Tournament Creation Flow', () {
    testWidgets('user can create and start a tournament', (tester) async {
      // Launch app
      await tester.pumpWidget(MyApp());
      await tester.pumpAndSettle();
      
      // Login
      await tester.enterText(find.byKey(Key('email_field')), 'test@test.com');
      await tester.enterText(find.byKey(Key('password_field')), 'password123');
      await tester.tap(find.byKey(Key('login_button')));
      await tester.pumpAndSettle();
      
      // Navigate to tournament creation
      await tester.tap(find.byIcon(Icons.emoji_events));
      await tester.pumpAndSettle();
      await tester.tap(find.byKey(Key('create_tournament_button')));
      await tester.pumpAndSettle();
      
      // Fill tournament details
      await tester.enterText(find.byKey(Key('tournament_name')), 'Test Tournament');
      await tester.tap(find.text('Knockout'));
      await tester.pumpAndSettle();
      
      // Add participants
      for (int i = 0; i < 4; i++) {
        await tester.tap(find.byKey(Key('add_participant_button')));
        await tester.enterText(find.byKey(Key('participant_name_$i')), 'Player ${i + 1}');
      }
      
      // Create tournament
      await tester.tap(find.byKey(Key('submit_tournament_button')));
      await tester.pumpAndSettle();
      
      // Verify tournament created
      expect(find.text('Test Tournament'), findsOneWidget);
      expect(find.text('Player 1'), findsOneWidget);
      expect(find.text('Player 2'), findsOneWidget);
      
      // Verify bracket structure
      expect(find.byType(TournamentBracketWidget), findsOneWidget);
    });
  });
}
```



## Performance Considerations

### 1. Image Loading and Caching

**Strategy**:
- استفاده از `cached_network_image` برای cache کردن avatars و post images
- Lazy loading برای images در feed
- Image compression قبل از upload (max 1MB)
- استفاده از Supabase Storage CDN
- Placeholder images در حین loading

**Implementation**:
```dart
CachedNetworkImage(
  imageUrl: user.avatarUrl,
  placeholder: (context, url) => ShimmerPlaceholder(),
  errorWidget: (context, url, error) => DefaultAvatar(),
  memCacheWidth: 200,
  memCacheHeight: 200,
)
```

### 2. Infinite Scroll Optimization

**Strategy**:
- Pagination با limit 20 posts per page
- Prefetch next page وقتی کاربر به 80% صفحه رسید
- Virtual scrolling برای لیست‌های بلند
- Dispose کردن widgets خارج از viewport

**Implementation**:
```dart
InfiniteScrollPagination<int, Post>(
  pagingController: _pagingController,
  builderDelegate: PagedChildBuilderDelegate<Post>(
    itemBuilder: (context, post, index) => PostCard(post: post),
  ),
)
```

### 3. Realtime Connection Management

**Strategy**:
- استفاده از single Supabase Realtime connection
- Subscribe فقط به channels مورد نیاز
- Unsubscribe وقتی widget dispose می‌شود
- Throttle کردن updates (max 10 updates/second)
- Batch کردن multiple updates

### 4. Game Performance (Flame)

**Strategy**:
- Target 60 FPS
- Object pooling برای game objects
- Spatial hashing برای collision detection
- Limit کردن particle effects
- استفاده از sprite sheets
- Optimize کردن render tree

**Metrics to Monitor**:
- Frame render time (باید < 16ms برای 60 FPS)
- Memory usage (باید < 200MB)
- Network latency (باید < 100ms برای multiplayer)

### 5. State Management Optimization

**Strategy**:
- استفاده از Riverpod providers با proper scope
- Avoid unnecessary rebuilds با `select`
- استفاده از `autoDispose` برای providers موقت
- Cache کردن computed values
- Debounce کردن user inputs

**Example**:
```dart
final userStatsProvider = FutureProvider.autoDispose.family<UserStats, String>(
  (ref, userId) async {
    final repository = ref.watch(profileRepositoryProvider);
    return repository.getUserStats(userId);
  },
);
```

### 6. AI Request Optimization

**Strategy**:
- Cache کردن AI responses برای queries مشابه
- Debounce کردن voice input (500ms)
- Streaming responses برای بهبود perceived performance
- Fallback به cached/template responses در صورت timeout
- Rate limiting برای جلوگیری از API quota exhaustion

### 7. Database Query Optimization

**Strategy**:
- استفاده از indexes مناسب در Supabase
- Limit کردن تعداد joins
- استفاده از materialized views برای queries پیچیده
- Pagination برای همه list queries
- استفاده از RPC functions برای complex operations

**Example Indexes**:
```sql
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_matches_tournament_id ON matches(tournament_id);
CREATE INDEX idx_leaderboard_game_type_rank ON leaderboard_entries(game_type, rank);
```



## Security Considerations

### 1. Authentication & Authorization

**Measures**:
- استفاده از Supabase Auth با JWT tokens
- Refresh token rotation
- Session timeout بعد از 7 روز inactivity
- Multi-factor authentication (optional)
- Rate limiting برای login attempts (max 5 per 15 minutes)

**Row Level Security (RLS) Policies**:
```sql
-- Users can only read their own profile
CREATE POLICY "Users can view own profile"
  ON users FOR SELECT
  USING (auth.uid() = id);

-- Users can only update their own profile
CREATE POLICY "Users can update own profile"
  ON users FOR UPDATE
  USING (auth.uid() = id);

-- Users can view public posts
CREATE POLICY "Anyone can view posts"
  ON posts FOR SELECT
  USING (true);

-- Users can only create posts as themselves
CREATE POLICY "Users can create own posts"
  ON posts FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Users can only update their own posts
CREATE POLICY "Users can update own posts"
  ON posts FOR UPDATE
  USING (auth.uid() = user_id);
```

### 2. API Key Protection

**Measures**:
- همه API keys در `.env` file (never committed)
- استفاده از `flutter_dotenv` برای load کردن env variables
- Supabase anon key فقط برای client-side (RLS محافظت می‌کند)
- Gemini API key فقط در Edge Functions (server-side)
- Firebase config در `google-services.json` (gitignored)

**Example `.env`**:
```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
GEMINI_API_KEY=your-gemini-key
```

### 3. Score Validation (Anti-Cheat)

**Server-Side Validation**:
- همه scores از طریق Supabase Edge Function validate می‌شوند
- بررسی physical possibility (e.g., score نمی‌تواند بیشتر از max possible باشد)
- بررسی time constraints (e.g., game نمی‌تواند در 1 ثانیه تمام شود)
- بررسی action sequence (e.g., actions باید logical order داشته باشند)
- Anomaly detection برای suspicious patterns

**Edge Function Example**:
```typescript
export async function validateGameScore(req: Request) {
  const { sessionId, userId, score, gameActions } = await req.json();
  
  // Verify user is in session
  const session = await supabase
    .from('game_sessions')
    .select('*')
    .eq('id', sessionId)
    .single();
  
  if (!session) return { valid: false, reason: 'Invalid session' };
  
  // Validate score based on game type
  const maxPossibleScore = calculateMaxScore(session.game_type, gameActions);
  if (score > maxPossibleScore) {
    return { valid: false, reason: 'Score exceeds maximum possible' };
  }
  
  // Validate time constraints
  const gameDuration = Date.now() - new Date(session.created_at).getTime();
  const minPossibleDuration = calculateMinDuration(session.game_type, score);
  if (gameDuration < minPossibleDuration) {
    return { valid: false, reason: 'Game completed too quickly' };
  }
  
  // All checks passed
  return { valid: true, validatedScore: score };
}
```

### 4. Input Validation & Sanitization

**Measures**:
- Validate همه user inputs در client و server
- Sanitize کردن text inputs برای جلوگیری از XSS
- Length limits برای همه text fields
- Format validation برای emails, URLs, etc.
- استفاده از prepared statements (Supabase به صورت پیش‌فرض)

### 5. Data Privacy

**Measures**:
- GDPR compliance: users می‌توانند data خود را export/delete کنند
- Encryption at rest (Supabase default)
- Encryption in transit (HTTPS/WSS)
- Minimal data collection
- Clear privacy policy
- User consent برای analytics

### 6. Realtime Security

**Measures**:
- RLS policies برای Realtime channels
- Users فقط می‌توانند به channels مجاز subscribe کنند
- Validate کردن همه realtime messages در server
- Rate limiting برای realtime actions

**Example RLS for Realtime**:
```sql
-- Users can only subscribe to their own game sessions
CREATE POLICY "Users can subscribe to own games"
  ON game_sessions FOR SELECT
  USING (
    id IN (
      SELECT session_id FROM game_players
      WHERE user_id = auth.uid()
    )
  );
```

### 7. Content Moderation

**Measures**:
- Profanity filter برای posts و comments
- Report system برای inappropriate content
- Admin panel برای content review
- Automatic flagging برای suspicious content
- User blocking/muting capabilities



## Dependencies

### Core Flutter Packages

```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # State Management
  flutter_riverpod: ^2.4.9
  riverpod_annotation: ^2.3.3
  
  # Backend & Database
  supabase_flutter: ^2.0.0
  
  # Firebase
  firebase_core: ^2.24.0
  firebase_messaging: ^14.7.6
  firebase_analytics: ^10.7.4
  firebase_crashlytics: ^3.4.8
  
  # AI & Voice
  google_generative_ai: ^0.2.0
  speech_to_text: ^6.5.1
  flutter_tts: ^3.8.3
  
  # Game Engine
  flame: ^1.12.0
  flame_audio: ^2.1.4
  
  # UI & Animations
  lottie: ^2.7.0
  flutter_animate: ^4.3.0
  google_fonts: ^6.1.0
  shimmer: ^3.0.0
  
  # Images & Media
  cached_network_image: ^3.3.0
  image_picker: ^1.0.5
  image: ^4.1.3
  
  # Utilities
  infinite_scroll_pagination: ^4.0.0
  intl: ^0.18.1
  flutter_dotenv: ^5.1.0
  uuid: ^4.2.2
  equatable: ^2.0.5
  freezed_annotation: ^2.4.1
  json_annotation: ^4.8.1
  
  # Networking
  dio: ^5.4.0
  connectivity_plus: ^5.0.2
  
  # Local Storage
  shared_preferences: ^2.2.2
  hive: ^2.2.3
  hive_flutter: ^1.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  
  # Code Generation
  build_runner: ^2.4.7
  riverpod_generator: ^2.3.9
  freezed: ^2.4.6
  json_serializable: ^6.7.1
  
  # Testing
  mockito: ^5.4.4
  integration_test:
    sdk: flutter
  
  # Linting
  flutter_lints: ^3.0.1
```

### External Services

1. **Supabase**:
   - PostgreSQL Database
   - Authentication
   - Realtime subscriptions
   - Storage (for images)
   - Edge Functions (for server-side logic)
   - URL: https://supabase.com

2. **Firebase**:
   - Cloud Messaging (FCM) for push notifications
   - Analytics for user behavior tracking
   - Crashlytics for crash reporting
   - URL: https://firebase.google.com

3. **Google Gemini AI**:
   - Generative AI API for tournament generation
   - Natural language processing
   - URL: https://ai.google.dev

4. **Google Fonts**:
   - Orbitron font for headers
   - Inter/Roboto fonts for body text
   - URL: https://fonts.google.com

### Platform-Specific Dependencies

**Android** (`android/app/build.gradle`):
```gradle
dependencies {
    implementation 'com.google.firebase:firebase-messaging:23.3.1'
    implementation 'com.google.android.gms:play-services-auth:20.7.0'
}
```

**Permissions** (`android/app/src/main/AndroidManifest.xml`):
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.VIBRATE" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

### Development Tools

- **Flutter SDK**: 3.16.0 or higher
- **Dart SDK**: 3.2.0 or higher
- **Android Studio**: Latest stable version
- **VS Code**: با Flutter و Dart extensions
- **Git**: برای version control
- **Supabase CLI**: برای local development و migrations

### Environment Setup

**Required Environment Variables** (`.env`):
```env
# Supabase
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key

# Gemini AI
GEMINI_API_KEY=your_gemini_api_key

# App Config
APP_NAME=BERMUDA AI
APP_VERSION=1.0.0
ENVIRONMENT=development
```

### Minimum Requirements

**Android**:
- Minimum SDK: 21 (Android 5.0 Lollipop)
- Target SDK: 34 (Android 14)
- Compile SDK: 34

**Device Requirements**:
- RAM: حداقل 2GB
- Storage: حداقل 100MB free space
- Internet: Required for all features
- Microphone: Required for voice control



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

این بخش شامل properties و invariants کلیدی است که باید در سراسر سیستم حفظ شوند:

### Authentication Properties

1. **P1**: ∀ user, session: `isAuthenticated(user) ⟹ hasValidSession(session) ∧ session.userId = user.id`
   - هر کاربر authenticated باید session معتبر داشته باشد
   - **Validates: Requirements 1.1, 27.1**

2. **P2**: ∀ action: `requiresAuth(action) ⟹ isAuthenticated(currentUser)`
   - هر action که نیاز به authentication دارد، فقط توسط کاربر authenticated قابل اجراست
   - **Validates: Requirement 17.3**

3. **P3**: ∀ user: `signOut(user) ⟹ ¬hasValidSession(user.session)`
   - بعد از sign out، session کاربر نامعتبر می‌شود
   - **Validates: Requirement 1.4**

### Tournament Properties

4. **P4**: ∀ tournament: `tournament.type = knockout ∧ |tournament.participants| = n ⟹ |tournament.matches| = n - 1`
   - تورنمنت knockout با n شرکت‌کننده باید دقیقاً n-1 مسابقه داشته باشد
   - **Validates: Requirement 5.3**

5. **P5**: ∀ tournament: `tournament.type = knockout ⟹ isPowerOfTwo(|tournament.participants|)`
   - تعداد شرکت‌کنندگان در knockout باید توان 2 باشد
   - **Validates: Requirements 5.2, 25.3**

6. **P6**: ∀ match ∈ tournament.matches: `match.winnerId ∈ {match.participant1Id, match.participant2Id}`
   - برنده هر مسابقه باید یکی از دو شرکت‌کننده باشد
   - **Validates: Requirement 6.1**

7. **P7**: ∀ tournament, round: `∀ participant: count(participant, round) ≤ 1`
   - هر شرکت‌کننده حداکثر یک بار در هر round بازی می‌کند
   - **Validates: Requirement 5.7**

### Game Session Properties

8. **P8**: ∀ session: `session.status = active ⟹ |session.players| ≥ minPlayers(session.type)`
   - session فعال باید حداقل تعداد بازیکن مورد نیاز را داشته باشد
   - **Validates: Requirements 9.1, 9.2, 9.3, 9.5**

9. **P9**: ∀ session: `session.status = finished ⟹ ∃ winner ∈ session.players`
   - session تمام شده باید برنده داشته باشد
   - **Validates: Requirement 6.4**

10. **P10**: ∀ player ∈ session.players: `player.score ≥ 0 ∧ player.score ≤ maxScore(session.type)`
    - score هر بازیکن باید در محدوده معتبر باشد
    - **Validates: Requirement 11.2**

11. **P11**: ∀ action ∈ session.actions: `action.timestamp ≥ session.createdAt ∧ action.timestamp ≤ session.finishedAt`
    - همه actions باید در بازه زمانی session باشند
    - **Validates: Requirement 11.4**

### Leaderboard Properties

12. **P12**: ∀ leaderboard: `∀ i, j: i < j ⟹ leaderboard[i].score ≥ leaderboard[j].score`
    - leaderboard همیشه sorted است (descending)

13. **P13**: ∀ entry ∈ leaderboard: `entry.rank = position(entry, leaderboard)`
    - rank هر entry باید با position آن در leaderboard مطابقت داشته باشد

14. **P14**: ∀ user: `user.stats.totalGamesPlayed = user.stats.totalWins + user.stats.totalLosses`
    - مجموع برد و باخت باید با تعداد کل بازی‌ها برابر باشد

### Social Feed Properties

15. **P15**: ∀ post: `post.likesCount = |{like | like.postId = post.id}|`
    - تعداد لایک‌های post باید با تعداد واقعی لایک‌ها برابر باشد

16. **P16**: ∀ post: `post.commentsCount = |{comment | comment.postId = post.id}|`
    - تعداد کامنت‌های post باید با تعداد واقعی کامنت‌ها برابر باشد

17. **P17**: ∀ user, post: `hasLiked(user, post) ⟹ ∃ like: like.userId = user.id ∧ like.postId = post.id`
    - اگر کاربر post را لایک کرده، باید رکورد like وجود داشته باشد

### Realtime Sync Properties

18. **P18**: ∀ clients ∈ session: `eventually(∀ c1, c2 ∈ clients: c1.state = c2.state)`
    - همه clients در نهایت به یک state می‌رسند (eventual consistency)

19. **P19**: ∀ action: `broadcast(action) ⟹ ∀ client ∈ subscribers: receives(client, action)`
    - هر action broadcast شده باید توسط همه subscribers دریافت شود

20. **P20**: ∀ actions: `order(actions) = sortBy(actions, timestamp)`
    - ترتیب اعمال actions باید بر اساس timestamp باشد

### Data Integrity Properties

21. **P21**: ∀ model: `fromJson(toJson(model)) = model`
    - serialization و deserialization باید idempotent باشد

22. **P22**: ∀ foreignKey: `∃ referencedRecord: foreignKey.value = referencedRecord.id`
    - همه foreign keys باید به رکوردهای موجود اشاره کنند

23. **P23**: ∀ user: `user.email ≠ null ∧ isValidEmail(user.email) ∧ isUnique(user.email)`
    - email باید معتبر و unique باشد

### Voice Control Properties

24. **P24**: ∀ command: `wakeWordDetected() ⟹ startListening()`
    - تشخیص wake word باید listening را شروع کند

25. **P25**: ∀ transcript: `parseCommand(transcript) ⟹ ∃ action: executeAction(action)`
    - هر command معتبر باید به یک action قابل اجرا تبدیل شود

### Security Properties

26. **P26**: ∀ operation: `requiresAuth(operation) ∧ ¬isAuthenticated(user) ⟹ reject(operation)`
    - عملیات‌های محافظت شده باید برای کاربران غیر authenticated رد شوند

27. **P27**: ∀ score: `submitScore(score) ⟹ validateServerSide(score)`
    - همه scores باید server-side validate شوند

28. **P28**: ∀ user, resource: `canAccess(user, resource) ⟹ hasPermission(user, resource)`
    - دسترسی به منابع فقط با permission مجاز است

