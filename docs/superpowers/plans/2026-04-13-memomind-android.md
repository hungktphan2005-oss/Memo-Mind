# MemoMind Android Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Xây dựng Android app MemoMind với Jetpack Compose, Room DB (offline-first), Retrofit để gọi API backend, thuật toán SM-2, WorkManager nhắc nhở, và TTS.

**Architecture:** MVVM + Repository pattern. Room cho local storage (offline-first). Retrofit + OkHttp cho network. Hilt cho DI. Navigation Compose cho điều hướng. WorkManager cho background tasks.

**Tech Stack:** Kotlin, Jetpack Compose, Room, Retrofit, Hilt, Navigation Compose, WorkManager, Material 3

---

## File Structure

```
app/src/main/java/com/example/memomind/
├── MemoMindApp.kt                           # Application class (Hilt)
├── MainActivity.kt                          # Single activity
├── di/
│   ├── AppModule.kt                         # Room, Retrofit, TTS providers
│   └── RepositoryModule.kt                  # Repository bindings
├── data/
│   ├── local/
│   │   ├── MemoMindDatabase.kt              # Room database
│   │   ├── entity/
│   │   │   ├── UserEntity.kt
│   │   │   ├── DeckEntity.kt
│   │   │   └── CardEntity.kt
│   │   └── dao/
│   │       ├── DeckDao.kt
│   │       └── CardDao.kt
│   ├── remote/
│   │   ├── ApiService.kt                    # Retrofit interface
│   │   ├── AuthInterceptor.kt               # Token interceptor
│   │   └── dto/
│   │       ├── AuthDto.kt
│   │       ├── DeckDto.kt
│   │       ├── CardDto.kt
│   │       └── SyncDto.kt
│   └── repository/
│       ├── AuthRepository.kt
│       ├── DeckRepository.kt
│       └── CardRepository.kt
├── domain/
│   └── model/
│       ├── User.kt
│       ├── Deck.kt
│       └── Card.kt
├── ui/
│   ├── theme/
│   │   ├── Color.kt
│   │   ├── Type.kt
│   │   └── Theme.kt
│   ├── navigation/
│   │   └── NavGraph.kt
│   ├── auth/
│   │   ├── AuthViewModel.kt
│   │   └── AuthScreen.kt
│   ├── home/
│   │   ├── HomeViewModel.kt
│   │   └── HomeScreen.kt
│   ├── deck/
│   │   ├── DeckViewModel.kt
│   │   ├── DeckDetailScreen.kt
│   │   └── AddEditCardScreen.kt
│   ├── review/
│   │   ├── ReviewViewModel.kt
│   │   └── ReviewScreen.kt
│   └── stats/
│       ├── StatsViewModel.kt
│       └── StatsScreen.kt
├── worker/
│   ├── DailyReminderWorker.kt
│   └── SyncWorker.kt
└── util/
    ├── SM2Algorithm.kt
    └── TokenManager.kt
```

---

### Task 1: Project Setup - Compose & Dependencies

**Files:**
- Modify: `build.gradle.kts` (root)
- Modify: `app/build.gradle.kts`
- Modify: `settings.gradle.kts`
- Modify: `gradle/libs.versions.toml`

- [ ] **Step 1: Update version catalog**

Replace `gradle/libs.versions.toml` with full dependencies:
```toml
[versions]
agp = "8.7.3"
kotlin = "2.0.21"
coreKtx = "1.15.0"
lifecycleRuntimeKtx = "2.8.7"
activityCompose = "1.9.3"
composeBom = "2024.12.01"
navigationCompose = "2.8.5"
hilt = "2.53.1"
hiltNavigationCompose = "1.2.0"
room = "2.6.1"
retrofit = "2.11.0"
okhttp = "4.12.0"
workmanager = "2.10.0"
hiltWork = "1.2.0"
datastore = "1.1.1"
ksp = "2.0.21-1.0.28"
junit = "4.13.2"
junitExt = "1.2.1"
espresso = "3.6.1"
appcompat = "1.7.0"
material = "1.12.0"

[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
androidx-lifecycle-runtime-ktx = { group = "androidx.lifecycle", name = "lifecycle-runtime-ktx", version.ref = "lifecycleRuntimeKtx" }
androidx-lifecycle-viewmodel-compose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycleRuntimeKtx" }
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityCompose" }
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-ui-graphics = { group = "androidx.compose.ui", name = "ui-graphics" }
androidx-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
androidx-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
androidx-material3 = { group = "androidx.compose.material3", name = "material3" }
androidx-material-icons-extended = { group = "androidx.compose.material", name = "material-icons-extended" }
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }

# Hilt
hilt-android = { group = "com.google.dagger", name = "hilt-android", version.ref = "hilt" }
hilt-compiler = { group = "com.google.dagger", name = "hilt-compiler", version.ref = "hilt" }
hilt-navigation-compose = { group = "androidx.hilt", name = "hilt-navigation-compose", version.ref = "hiltNavigationCompose" }
hilt-work = { group = "androidx.hilt", name = "hilt-work", version.ref = "hiltWork" }
hilt-work-compiler = { group = "androidx.hilt", name = "hilt-compiler", version.ref = "hiltWork" }

# Room
room-runtime = { group = "androidx.room", name = "room-runtime", version.ref = "room" }
room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "room" }
room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "room" }

# Retrofit
retrofit = { group = "com.squareup.retrofit2", name = "retrofit", version.ref = "retrofit" }
retrofit-gson = { group = "com.squareup.retrofit2", name = "converter-gson", version.ref = "retrofit" }
okhttp-logging = { group = "com.squareup.okhttp3", name = "logging-interceptor", version.ref = "okhttp" }

# WorkManager
workmanager = { group = "androidx.work", name = "work-runtime-ktx", version.ref = "workmanager" }

# DataStore
datastore-preferences = { group = "androidx.datastore", name = "datastore-preferences", version.ref = "datastore" }

# Testing
junit = { group = "junit", name = "junit", version.ref = "junit" }
androidx-junit = { group = "androidx.test.ext", name = "junit", version.ref = "junitExt" }
androidx-espresso-core = { group = "androidx.test.espresso", name = "espresso-core", version.ref = "espresso" }
androidx-appcompat = { group = "androidx.appcompat", name = "appcompat", version.ref = "appcompat" }
material = { group = "com.google.android.material", name = "material", version.ref = "material" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

- [ ] **Step 2: Update root build.gradle.kts**

Replace `build.gradle.kts`:
```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false
    alias(libs.plugins.kotlin.compose) apply false
    alias(libs.plugins.hilt) apply false
    alias(libs.plugins.ksp) apply false
}
```

- [ ] **Step 3: Update app/build.gradle.kts**

Replace `app/build.gradle.kts`:
```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.hilt)
    alias(libs.plugins.ksp)
}

android {
    namespace = "com.example.memomind"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.memomind"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = "17"
    }

    buildFeatures {
        compose = true
    }
}

dependencies {
    // Core
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.lifecycle.runtime.ktx)
    implementation(libs.androidx.lifecycle.viewmodel.compose)
    implementation(libs.androidx.activity.compose)

    // Compose
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.ui)
    implementation(libs.androidx.ui.graphics)
    implementation(libs.androidx.ui.tooling.preview)
    implementation(libs.androidx.material3)
    implementation(libs.androidx.material.icons.extended)
    implementation(libs.androidx.navigation.compose)
    debugImplementation(libs.androidx.ui.tooling)

    // Hilt
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
    implementation(libs.hilt.navigation.compose)
    implementation(libs.hilt.work)
    ksp(libs.hilt.work.compiler)

    // Room
    implementation(libs.room.runtime)
    implementation(libs.room.ktx)
    ksp(libs.room.compiler)

    // Retrofit
    implementation(libs.retrofit)
    implementation(libs.retrofit.gson)
    implementation(libs.okhttp.logging)

    // WorkManager
    implementation(libs.workmanager)

    // DataStore
    implementation(libs.datastore.preferences)

    // Testing
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
}
```

- [ ] **Step 4: Sync and verify build**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
./gradlew assembleDebug
# Expected: BUILD SUCCESSFUL
```

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "feat(android): setup Compose, Hilt, Room, Retrofit dependencies"
```

---

### Task 2: Theme, Application Class & MainActivity

**Files:**
- Create: `app/src/main/java/com/example/memomind/MemoMindApp.kt`
- Create: `app/src/main/java/com/example/memomind/MainActivity.kt`
- Create: `app/src/main/java/com/example/memomind/ui/theme/Color.kt`
- Create: `app/src/main/java/com/example/memomind/ui/theme/Type.kt`
- Create: `app/src/main/java/com/example/memomind/ui/theme/Theme.kt`
- Modify: `app/src/main/AndroidManifest.xml`

- [ ] **Step 1: Create Color.kt**

Create `app/src/main/java/com/example/memomind/ui/theme/Color.kt`:
```kotlin
package com.example.memomind.ui.theme

import androidx.compose.ui.graphics.Color

val Purple80 = Color(0xFFD0BCFF)
val PurpleGrey80 = Color(0xFFCCC2DC)
val Pink80 = Color(0xFFEFB8C8)

val Purple40 = Color(0xFF6650a4)
val PurpleGrey40 = Color(0xFF625b71)
val Pink40 = Color(0xFF7D5260)

val CardFront = Color(0xFF4A6CF7)
val CardBack = Color(0xFF6C63FF)
val Success = Color(0xFF4CAF50)
val Warning = Color(0xFFFF9800)
val Error = Color(0xFFF44336)
```

- [ ] **Step 2: Create Type.kt**

Create `app/src/main/java/com/example/memomind/ui/theme/Type.kt`:
```kotlin
package com.example.memomind.ui.theme

import androidx.compose.material3.Typography
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.sp

val Typography = Typography(
    headlineLarge = TextStyle(
        fontWeight = FontWeight.Bold,
        fontSize = 28.sp,
        lineHeight = 36.sp,
    ),
    headlineMedium = TextStyle(
        fontWeight = FontWeight.SemiBold,
        fontSize = 24.sp,
        lineHeight = 32.sp,
    ),
    titleLarge = TextStyle(
        fontWeight = FontWeight.SemiBold,
        fontSize = 20.sp,
        lineHeight = 28.sp,
    ),
    bodyLarge = TextStyle(
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp,
    ),
    bodyMedium = TextStyle(
        fontWeight = FontWeight.Normal,
        fontSize = 14.sp,
        lineHeight = 20.sp,
    ),
    labelLarge = TextStyle(
        fontWeight = FontWeight.Medium,
        fontSize = 14.sp,
        lineHeight = 20.sp,
    ),
)
```

- [ ] **Step 3: Create Theme.kt**

Create `app/src/main/java/com/example/memomind/ui/theme/Theme.kt`:
```kotlin
package com.example.memomind.ui.theme

import android.os.Build
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.platform.LocalContext

private val DarkColorScheme = darkColorScheme(
    primary = Purple80,
    secondary = PurpleGrey80,
    tertiary = Pink80,
)

private val LightColorScheme = lightColorScheme(
    primary = Purple40,
    secondary = PurpleGrey40,
    tertiary = Pink40,
)

@Composable
fun MemoMindTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content,
    )
}
```

- [ ] **Step 4: Create MemoMindApp.kt**

Create `app/src/main/java/com/example/memomind/MemoMindApp.kt`:
```kotlin
package com.example.memomind

import android.app.Application
import androidx.hilt.work.HiltWorkerFactory
import androidx.work.Configuration
import dagger.hilt.android.HiltAndroidApp
import javax.inject.Inject

@HiltAndroidApp
class MemoMindApp : Application(), Configuration.Provider {

    @Inject
    lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .build()
}
```

- [ ] **Step 5: Create MainActivity.kt**

Create `app/src/main/java/com/example/memomind/MainActivity.kt`:
```kotlin
package com.example.memomind

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.ui.Modifier
import com.example.memomind.ui.theme.MemoMindTheme
import dagger.hilt.android.AndroidEntryPoint

@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MemoMindTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    // NavGraph will be added in Task 7
                }
            }
        }
    }
}
```

- [ ] **Step 6: Update AndroidManifest.xml**

Replace `app/src/main/AndroidManifest.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application
        android:name=".MemoMindApp"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="MemoMind"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.Material3.DayNight.NoActionBar"
        tools:targetApi="31">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.Material3.DayNight.NoActionBar">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

- [ ] **Step 7: Build and verify**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
./gradlew assembleDebug
# Expected: BUILD SUCCESSFUL
```

- [ ] **Step 8: Commit**

```bash
git add app/
git commit -m "feat(android): add theme, Application class, MainActivity with Compose"
```

---

### Task 3: Data Layer - Room Entities & DAOs

**Files:**
- Create: `app/src/main/java/com/example/memomind/data/local/entity/UserEntity.kt`
- Create: `app/src/main/java/com/example/memomind/data/local/entity/DeckEntity.kt`
- Create: `app/src/main/java/com/example/memomind/data/local/entity/CardEntity.kt`
- Create: `app/src/main/java/com/example/memomind/data/local/dao/DeckDao.kt`
- Create: `app/src/main/java/com/example/memomind/data/local/dao/CardDao.kt`
- Create: `app/src/main/java/com/example/memomind/data/local/MemoMindDatabase.kt`

- [ ] **Step 1: Create UserEntity**

Create `app/src/main/java/com/example/memomind/data/local/entity/UserEntity.kt`:
```kotlin
package com.example.memomind.data.local.entity

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "users")
data class UserEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val serverId: String? = null,
    val email: String,
    val name: String,
)
```

- [ ] **Step 2: Create DeckEntity**

Create `app/src/main/java/com/example/memomind/data/local/entity/DeckEntity.kt`:
```kotlin
package com.example.memomind.data.local.entity

import androidx.room.Entity
import androidx.room.PrimaryKey

enum class SyncStatus { SYNCED, PENDING_UPLOAD, PENDING_DELETE }

@Entity(tableName = "decks")
data class DeckEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val serverId: String? = null,
    val name: String,
    val description: String = "",
    val cardCount: Int = 0,
    val syncStatus: SyncStatus = SyncStatus.PENDING_UPLOAD,
    val createdAt: Long = System.currentTimeMillis(),
    val updatedAt: Long = System.currentTimeMillis(),
)
```

- [ ] **Step 3: Create CardEntity**

Create `app/src/main/java/com/example/memomind/data/local/entity/CardEntity.kt`:
```kotlin
package com.example.memomind.data.local.entity

import androidx.room.Entity
import androidx.room.ForeignKey
import androidx.room.Index
import androidx.room.PrimaryKey

@Entity(
    tableName = "cards",
    foreignKeys = [
        ForeignKey(
            entity = DeckEntity::class,
            parentColumns = ["id"],
            childColumns = ["deckId"],
            onDelete = ForeignKey.CASCADE,
        )
    ],
    indices = [Index("deckId")]
)
data class CardEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val serverId: String? = null,
    val deckId: Long,
    val front: String,
    val back: String,
    val easeFactor: Double = 2.5,
    val interval: Int = 0,
    val repetitions: Int = 0,
    val nextReviewDate: Long = System.currentTimeMillis(),
    val lastReviewDate: Long? = null,
    val syncStatus: SyncStatus = SyncStatus.PENDING_UPLOAD,
    val createdAt: Long = System.currentTimeMillis(),
    val updatedAt: Long = System.currentTimeMillis(),
)
```

- [ ] **Step 4: Create DeckDao**

Create `app/src/main/java/com/example/memomind/data/local/dao/DeckDao.kt`:
```kotlin
package com.example.memomind.data.local.dao

import androidx.room.*
import com.example.memomind.data.local.entity.DeckEntity
import com.example.memomind.data.local.entity.SyncStatus
import kotlinx.coroutines.flow.Flow

@Dao
interface DeckDao {
    @Query("SELECT * FROM decks WHERE syncStatus != 'PENDING_DELETE' ORDER BY updatedAt DESC")
    fun getAllDecks(): Flow<List<DeckEntity>>

    @Query("SELECT * FROM decks WHERE id = :id")
    suspend fun getDeckById(id: Long): DeckEntity?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertDeck(deck: DeckEntity): Long

    @Update
    suspend fun updateDeck(deck: DeckEntity)

    @Query("DELETE FROM decks WHERE id = :id")
    suspend fun deleteDeck(id: Long)

    @Query("SELECT * FROM decks WHERE syncStatus = 'PENDING_UPLOAD'")
    suspend fun getPendingUploadDecks(): List<DeckEntity>

    @Query("SELECT * FROM decks WHERE syncStatus = 'PENDING_DELETE'")
    suspend fun getPendingDeleteDecks(): List<DeckEntity>

    @Query("UPDATE decks SET cardCount = (SELECT COUNT(*) FROM cards WHERE deckId = :deckId AND syncStatus != 'PENDING_DELETE') WHERE id = :deckId")
    suspend fun updateCardCount(deckId: Long)
}
```

- [ ] **Step 5: Create CardDao**

Create `app/src/main/java/com/example/memomind/data/local/dao/CardDao.kt`:
```kotlin
package com.example.memomind.data.local.dao

import androidx.room.*
import com.example.memomind.data.local.entity.CardEntity
import com.example.memomind.data.local.entity.SyncStatus
import kotlinx.coroutines.flow.Flow

@Dao
interface CardDao {
    @Query("SELECT * FROM cards WHERE deckId = :deckId AND syncStatus != 'PENDING_DELETE' ORDER BY createdAt DESC")
    fun getCardsByDeck(deckId: Long): Flow<List<CardEntity>>

    @Query("SELECT * FROM cards WHERE id = :id")
    suspend fun getCardById(id: Long): CardEntity?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertCard(card: CardEntity): Long

    @Update
    suspend fun updateCard(card: CardEntity)

    @Query("DELETE FROM cards WHERE id = :id")
    suspend fun deleteCard(id: Long)

    @Query("SELECT * FROM cards WHERE deckId = :deckId AND nextReviewDate <= :now AND syncStatus != 'PENDING_DELETE' ORDER BY nextReviewDate ASC")
    suspend fun getReviewCards(deckId: Long, now: Long = System.currentTimeMillis()): List<CardEntity>

    @Query("SELECT COUNT(*) FROM cards WHERE nextReviewDate <= :now AND syncStatus != 'PENDING_DELETE'")
    suspend fun getTotalReviewCount(now: Long = System.currentTimeMillis()): Int

    @Query("SELECT * FROM cards WHERE syncStatus = 'PENDING_UPLOAD'")
    suspend fun getPendingUploadCards(): List<CardEntity>

    @Query("SELECT * FROM cards WHERE syncStatus = 'PENDING_DELETE'")
    suspend fun getPendingDeleteCards(): List<CardEntity>

    @Query("SELECT COUNT(*) FROM cards WHERE deckId = :deckId AND syncStatus != 'PENDING_DELETE'")
    suspend fun getCardCountByDeck(deckId: Long): Int

    @Query("SELECT COUNT(*) FROM cards WHERE lastReviewDate IS NOT NULL AND syncStatus != 'PENDING_DELETE'")
    suspend fun getLearnedCardCount(): Int
}
```

- [ ] **Step 6: Create MemoMindDatabase**

Create `app/src/main/java/com/example/memomind/data/local/MemoMindDatabase.kt`:
```kotlin
package com.example.memomind.data.local

import androidx.room.Database
import androidx.room.RoomDatabase
import com.example.memomind.data.local.dao.CardDao
import com.example.memomind.data.local.dao.DeckDao
import com.example.memomind.data.local.entity.CardEntity
import com.example.memomind.data.local.entity.DeckEntity
import com.example.memomind.data.local.entity.UserEntity

@Database(
    entities = [UserEntity::class, DeckEntity::class, CardEntity::class],
    version = 1,
    exportSchema = false,
)
abstract class MemoMindDatabase : RoomDatabase() {
    abstract fun deckDao(): DeckDao
    abstract fun cardDao(): CardDao
}
```

- [ ] **Step 7: Build and verify**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
./gradlew assembleDebug
```

- [ ] **Step 8: Commit**

```bash
git add app/src/main/java/com/example/memomind/data/local/
git commit -m "feat(android): add Room entities, DAOs, and database"
```

---

### Task 4: Remote API Layer - Retrofit & DTOs

**Files:**
- Create: `app/src/main/java/com/example/memomind/data/remote/dto/AuthDto.kt`
- Create: `app/src/main/java/com/example/memomind/data/remote/dto/DeckDto.kt`
- Create: `app/src/main/java/com/example/memomind/data/remote/dto/CardDto.kt`
- Create: `app/src/main/java/com/example/memomind/data/remote/dto/SyncDto.kt`
- Create: `app/src/main/java/com/example/memomind/data/remote/ApiService.kt`
- Create: `app/src/main/java/com/example/memomind/data/remote/AuthInterceptor.kt`
- Create: `app/src/main/java/com/example/memomind/util/TokenManager.kt`

- [ ] **Step 1: Create TokenManager**

Create `app/src/main/java/com/example/memomind/util/TokenManager.kt`:
```kotlin
package com.example.memomind.util

import android.content.Context
import androidx.datastore.preferences.core.edit
import androidx.datastore.preferences.core.stringPreferencesKey
import androidx.datastore.preferences.preferencesDataStore
import dagger.hilt.android.qualifiers.ApplicationContext
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.map
import javax.inject.Inject
import javax.inject.Singleton

private val Context.dataStore by preferencesDataStore(name = "auth_prefs")

@Singleton
class TokenManager @Inject constructor(
    @ApplicationContext private val context: Context,
) {
    companion object {
        private val ACCESS_TOKEN = stringPreferencesKey("access_token")
        private val REFRESH_TOKEN = stringPreferencesKey("refresh_token")
        private val USER_ID = stringPreferencesKey("user_id")
        private val USER_NAME = stringPreferencesKey("user_name")
        private val USER_EMAIL = stringPreferencesKey("user_email")
    }

    val isLoggedIn = context.dataStore.data.map { prefs ->
        prefs[ACCESS_TOKEN] != null
    }

    suspend fun getAccessToken(): String? {
        return context.dataStore.data.first()[ACCESS_TOKEN]
    }

    suspend fun getRefreshToken(): String? {
        return context.dataStore.data.first()[REFRESH_TOKEN]
    }

    suspend fun saveTokens(accessToken: String, refreshToken: String) {
        context.dataStore.edit { prefs ->
            prefs[ACCESS_TOKEN] = accessToken
            prefs[REFRESH_TOKEN] = refreshToken
        }
    }

    suspend fun saveUser(id: String, name: String, email: String) {
        context.dataStore.edit { prefs ->
            prefs[USER_ID] = id
            prefs[USER_NAME] = name
            prefs[USER_EMAIL] = email
        }
    }

    suspend fun getUserName(): String? {
        return context.dataStore.data.first()[USER_NAME]
    }

    suspend fun clear() {
        context.dataStore.edit { it.clear() }
    }
}
```

- [ ] **Step 2: Create AuthDto**

Create `app/src/main/java/com/example/memomind/data/remote/dto/AuthDto.kt`:
```kotlin
package com.example.memomind.data.remote.dto

data class LoginRequest(val email: String, val password: String)
data class RegisterRequest(val email: String, val password: String, val name: String)
data class RefreshRequest(val refreshToken: String)

data class AuthResponse(
    val user: UserDto,
    val accessToken: String,
    val refreshToken: String,
)

data class UserDto(
    val _id: String,
    val email: String,
    val name: String,
)

data class TokenResponse(
    val accessToken: String,
    val refreshToken: String,
)
```

- [ ] **Step 3: Create DeckDto**

Create `app/src/main/java/com/example/memomind/data/remote/dto/DeckDto.kt`:
```kotlin
package com.example.memomind.data.remote.dto

data class DeckDto(
    val _id: String,
    val userId: String,
    val name: String,
    val description: String,
    val cardCount: Int,
    val createdAt: String,
    val updatedAt: String,
)

data class CreateDeckRequest(val name: String, val description: String = "")
data class UpdateDeckRequest(val name: String, val description: String)
```

- [ ] **Step 4: Create CardDto**

Create `app/src/main/java/com/example/memomind/data/remote/dto/CardDto.kt`:
```kotlin
package com.example.memomind.data.remote.dto

data class CardDto(
    val _id: String,
    val deckId: String,
    val userId: String,
    val front: String,
    val back: String,
    val easeFactor: Double,
    val interval: Int,
    val repetitions: Int,
    val nextReviewDate: String,
    val lastReviewDate: String?,
    val createdAt: String,
    val updatedAt: String,
)

data class CreateCardRequest(val front: String, val back: String)
data class UpdateCardRequest(val front: String, val back: String)
data class ReviewRequest(val quality: Int)
```

- [ ] **Step 5: Create SyncDto**

Create `app/src/main/java/com/example/memomind/data/remote/dto/SyncDto.kt`:
```kotlin
package com.example.memomind.data.remote.dto

data class SyncPushRequest(
    val decks: List<SyncDeckItem> = emptyList(),
    val cards: List<SyncCardItem> = emptyList(),
    val deletedDeckIds: List<String> = emptyList(),
    val deletedCardIds: List<String> = emptyList(),
)

data class SyncDeckItem(
    val localId: Long? = null,
    val serverId: String? = null,
    val name: String,
    val description: String,
    val cardCount: Int,
)

data class SyncCardItem(
    val localId: Long? = null,
    val serverId: String? = null,
    val deckServerId: String? = null,
    val front: String,
    val back: String,
    val easeFactor: Double,
    val interval: Int,
    val repetitions: Int,
    val nextReviewDate: String,
    val lastReviewDate: String?,
)

data class SyncPushResponse(
    val decks: List<SyncDeckResult>,
    val cards: List<SyncCardResult>,
)

data class SyncDeckResult(
    val _id: String,
    val name: String,
    val localId: Long? = null,
)

data class SyncCardResult(
    val _id: String,
    val front: String,
    val localId: Long? = null,
)

data class SyncPullResponse(
    val decks: List<DeckDto>,
    val cards: List<CardDto>,
    val serverTime: String,
)
```

- [ ] **Step 6: Create AuthInterceptor**

Create `app/src/main/java/com/example/memomind/data/remote/AuthInterceptor.kt`:
```kotlin
package com.example.memomind.data.remote

import com.example.memomind.util.TokenManager
import kotlinx.coroutines.runBlocking
import okhttp3.Interceptor
import okhttp3.Response
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class AuthInterceptor @Inject constructor(
    private val tokenManager: TokenManager,
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()

        // Skip auth header for auth endpoints
        if (request.url.encodedPath.contains("/api/auth/")) {
            return chain.proceed(request)
        }

        val token = runBlocking { tokenManager.getAccessToken() }
        val newRequest = if (token != null) {
            request.newBuilder()
                .header("Authorization", "Bearer $token")
                .build()
        } else {
            request
        }

        return chain.proceed(newRequest)
    }
}
```

- [ ] **Step 7: Create ApiService**

Create `app/src/main/java/com/example/memomind/data/remote/ApiService.kt`:
```kotlin
package com.example.memomind.data.remote

import com.example.memomind.data.remote.dto.*
import retrofit2.Response
import retrofit2.http.*

interface ApiService {
    // Auth
    @POST("api/auth/register")
    suspend fun register(@Body request: RegisterRequest): Response<AuthResponse>

    @POST("api/auth/login")
    suspend fun login(@Body request: LoginRequest): Response<AuthResponse>

    @POST("api/auth/refresh")
    suspend fun refresh(@Body request: RefreshRequest): Response<TokenResponse>

    // Decks
    @GET("api/decks")
    suspend fun getDecks(): Response<List<DeckDto>>

    @POST("api/decks")
    suspend fun createDeck(@Body request: CreateDeckRequest): Response<DeckDto>

    @PUT("api/decks/{id}")
    suspend fun updateDeck(@Path("id") id: String, @Body request: UpdateDeckRequest): Response<DeckDto>

    @DELETE("api/decks/{id}")
    suspend fun deleteDeck(@Path("id") id: String): Response<Unit>

    // Cards
    @GET("api/decks/{deckId}/cards")
    suspend fun getCards(@Path("deckId") deckId: String): Response<List<CardDto>>

    @POST("api/decks/{deckId}/cards")
    suspend fun createCard(@Path("deckId") deckId: String, @Body request: CreateCardRequest): Response<CardDto>

    @PUT("api/cards/{id}")
    suspend fun updateCard(@Path("id") id: String, @Body request: UpdateCardRequest): Response<CardDto>

    @DELETE("api/cards/{id}")
    suspend fun deleteCard(@Path("id") id: String): Response<Unit>

    // Review
    @GET("api/decks/{deckId}/review")
    suspend fun getReviewCards(@Path("deckId") deckId: String): Response<List<CardDto>>

    @POST("api/cards/{id}/review")
    suspend fun submitReview(@Path("id") id: String, @Body request: ReviewRequest): Response<CardDto>

    // Sync
    @POST("api/sync/push")
    suspend fun syncPush(@Body request: SyncPushRequest): Response<SyncPushResponse>

    @GET("api/sync/pull")
    suspend fun syncPull(@Query("since") since: String): Response<SyncPullResponse>
}
```

- [ ] **Step 8: Build and verify**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
./gradlew assembleDebug
```

- [ ] **Step 9: Commit**

```bash
git add app/src/main/java/com/example/memomind/data/remote/ app/src/main/java/com/example/memomind/util/
git commit -m "feat(android): add Retrofit ApiService, DTOs, AuthInterceptor, TokenManager"
```

---

### Task 5: DI Modules & SM-2 Utility

**Files:**
- Create: `app/src/main/java/com/example/memomind/di/AppModule.kt`
- Create: `app/src/main/java/com/example/memomind/util/SM2Algorithm.kt`

- [ ] **Step 1: Create SM2Algorithm**

Create `app/src/main/java/com/example/memomind/util/SM2Algorithm.kt`:
```kotlin
package com.example.memomind.util

import com.example.memomind.data.local.entity.CardEntity
import kotlin.math.roundToInt

data class SM2Result(
    val repetitions: Int,
    val easeFactor: Double,
    val interval: Int,
    val nextReviewDate: Long,
)

object SM2Algorithm {
    fun calculate(quality: Int, repetitions: Int, easeFactor: Double, interval: Int): SM2Result {
        require(quality in 0..5) { "Quality must be between 0 and 5" }

        var newRepetitions = repetitions
        var newInterval = interval
        var newEaseFactor = easeFactor

        if (quality >= 3) {
            newInterval = when (newRepetitions) {
                0 -> 1
                1 -> 6
                else -> (newInterval * newEaseFactor).roundToInt()
            }
            newRepetitions++
        } else {
            newRepetitions = 0
            newInterval = 1
        }

        newEaseFactor += (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
        if (newEaseFactor < 1.3) newEaseFactor = 1.3

        val nextReviewDate = System.currentTimeMillis() + newInterval * 24L * 60 * 60 * 1000

        return SM2Result(
            repetitions = newRepetitions,
            easeFactor = (newEaseFactor * 100).roundToInt() / 100.0,
            interval = newInterval,
            nextReviewDate = nextReviewDate,
        )
    }

    fun applyToCard(card: CardEntity, quality: Int): CardEntity {
        val result = calculate(quality, card.repetitions, card.easeFactor, card.interval)
        return card.copy(
            repetitions = result.repetitions,
            easeFactor = result.easeFactor,
            interval = result.interval,
            nextReviewDate = result.nextReviewDate,
            lastReviewDate = System.currentTimeMillis(),
            updatedAt = System.currentTimeMillis(),
        )
    }
}
```

- [ ] **Step 2: Create AppModule**

Create `app/src/main/java/com/example/memomind/di/AppModule.kt`:
```kotlin
package com.example.memomind.di

import android.content.Context
import androidx.room.Room
import com.example.memomind.data.local.MemoMindDatabase
import com.example.memomind.data.local.dao.CardDao
import com.example.memomind.data.local.dao.DeckDao
import com.example.memomind.data.remote.ApiService
import com.example.memomind.data.remote.AuthInterceptor
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.android.qualifiers.ApplicationContext
import dagger.hilt.components.SingletonComponent
import okhttp3.OkHttpClient
import okhttp3.logging.HttpLoggingInterceptor
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory
import javax.inject.Singleton

@Module
@InstallIn(SingletonComponent::class)
object AppModule {

    // TODO: Đổi thành IP thật của máy khi chạy trên thiết bị thật
    private const val BASE_URL = "http://10.0.2.2:3000/"

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): MemoMindDatabase {
        return Room.databaseBuilder(
            context,
            MemoMindDatabase::class.java,
            "memomind.db"
        ).build()
    }

    @Provides
    fun provideDeckDao(db: MemoMindDatabase): DeckDao = db.deckDao()

    @Provides
    fun provideCardDao(db: MemoMindDatabase): CardDao = db.cardDao()

    @Provides
    @Singleton
    fun provideOkHttpClient(authInterceptor: AuthInterceptor): OkHttpClient {
        return OkHttpClient.Builder()
            .addInterceptor(authInterceptor)
            .addInterceptor(HttpLoggingInterceptor().apply {
                level = HttpLoggingInterceptor.Level.BODY
            })
            .build()
    }

    @Provides
    @Singleton
    fun provideRetrofit(client: OkHttpClient): Retrofit {
        return Retrofit.Builder()
            .baseUrl(BASE_URL)
            .client(client)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }

    @Provides
    @Singleton
    fun provideApiService(retrofit: Retrofit): ApiService {
        return retrofit.create(ApiService::class.java)
    }
}
```

- [ ] **Step 3: Build and verify**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
./gradlew assembleDebug
```

- [ ] **Step 4: Commit**

```bash
git add app/src/main/java/com/example/memomind/di/ app/src/main/java/com/example/memomind/util/SM2Algorithm.kt
git commit -m "feat(android): add Hilt DI modules and SM-2 algorithm"
```

---

### Task 6: Repositories

**Files:**
- Create: `app/src/main/java/com/example/memomind/data/repository/AuthRepository.kt`
- Create: `app/src/main/java/com/example/memomind/data/repository/DeckRepository.kt`
- Create: `app/src/main/java/com/example/memomind/data/repository/CardRepository.kt`

- [ ] **Step 1: Create AuthRepository**

Create `app/src/main/java/com/example/memomind/data/repository/AuthRepository.kt`:
```kotlin
package com.example.memomind.data.repository

import com.example.memomind.data.remote.ApiService
import com.example.memomind.data.remote.dto.LoginRequest
import com.example.memomind.data.remote.dto.RegisterRequest
import com.example.memomind.util.TokenManager
import kotlinx.coroutines.flow.Flow
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class AuthRepository @Inject constructor(
    private val api: ApiService,
    private val tokenManager: TokenManager,
) {
    val isLoggedIn: Flow<Boolean> = tokenManager.isLoggedIn

    suspend fun login(email: String, password: String): Result<String> {
        return try {
            val response = api.login(LoginRequest(email, password))
            if (response.isSuccessful) {
                val body = response.body()!!
                tokenManager.saveTokens(body.accessToken, body.refreshToken)
                tokenManager.saveUser(body.user._id, body.user.name, body.user.email)
                Result.success(body.user.name)
            } else {
                Result.failure(Exception("Email hoặc mật khẩu không đúng"))
            }
        } catch (e: Exception) {
            Result.failure(Exception("Không thể kết nối server"))
        }
    }

    suspend fun register(name: String, email: String, password: String): Result<String> {
        return try {
            val response = api.register(RegisterRequest(email, password, name))
            if (response.isSuccessful) {
                val body = response.body()!!
                tokenManager.saveTokens(body.accessToken, body.refreshToken)
                tokenManager.saveUser(body.user._id, body.user.name, body.user.email)
                Result.success(body.user.name)
            } else {
                Result.failure(Exception("Email đã được sử dụng"))
            }
        } catch (e: Exception) {
            Result.failure(Exception("Không thể kết nối server"))
        }
    }

    suspend fun logout() {
        tokenManager.clear()
    }

    suspend fun getUserName(): String? = tokenManager.getUserName()
}
```

- [ ] **Step 2: Create DeckRepository**

Create `app/src/main/java/com/example/memomind/data/repository/DeckRepository.kt`:
```kotlin
package com.example.memomind.data.repository

import com.example.memomind.data.local.dao.DeckDao
import com.example.memomind.data.local.entity.DeckEntity
import com.example.memomind.data.local.entity.SyncStatus
import kotlinx.coroutines.flow.Flow
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class DeckRepository @Inject constructor(
    private val deckDao: DeckDao,
) {
    fun getAllDecks(): Flow<List<DeckEntity>> = deckDao.getAllDecks()

    suspend fun getDeckById(id: Long): DeckEntity? = deckDao.getDeckById(id)

    suspend fun createDeck(name: String, description: String = ""): Long {
        val deck = DeckEntity(
            name = name,
            description = description,
            syncStatus = SyncStatus.PENDING_UPLOAD,
        )
        return deckDao.insertDeck(deck)
    }

    suspend fun updateDeck(deck: DeckEntity) {
        deckDao.updateDeck(
            deck.copy(
                syncStatus = SyncStatus.PENDING_UPLOAD,
                updatedAt = System.currentTimeMillis(),
            )
        )
    }

    suspend fun deleteDeck(deck: DeckEntity) {
        if (deck.serverId != null) {
            deckDao.updateDeck(deck.copy(syncStatus = SyncStatus.PENDING_DELETE))
        } else {
            deckDao.deleteDeck(deck.id)
        }
    }
}
```

- [ ] **Step 3: Create CardRepository**

Create `app/src/main/java/com/example/memomind/data/repository/CardRepository.kt`:
```kotlin
package com.example.memomind.data.repository

import com.example.memomind.data.local.dao.CardDao
import com.example.memomind.data.local.dao.DeckDao
import com.example.memomind.data.local.entity.CardEntity
import com.example.memomind.data.local.entity.SyncStatus
import com.example.memomind.util.SM2Algorithm
import kotlinx.coroutines.flow.Flow
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class CardRepository @Inject constructor(
    private val cardDao: CardDao,
    private val deckDao: DeckDao,
) {
    fun getCardsByDeck(deckId: Long): Flow<List<CardEntity>> = cardDao.getCardsByDeck(deckId)

    suspend fun getCardById(id: Long): CardEntity? = cardDao.getCardById(id)

    suspend fun createCard(deckId: Long, front: String, back: String): Long {
        val card = CardEntity(
            deckId = deckId,
            front = front,
            back = back,
            syncStatus = SyncStatus.PENDING_UPLOAD,
        )
        val id = cardDao.insertCard(card)
        deckDao.updateCardCount(deckId)
        return id
    }

    suspend fun updateCard(card: CardEntity) {
        cardDao.updateCard(
            card.copy(
                syncStatus = SyncStatus.PENDING_UPLOAD,
                updatedAt = System.currentTimeMillis(),
            )
        )
    }

    suspend fun deleteCard(card: CardEntity) {
        if (card.serverId != null) {
            cardDao.updateCard(card.copy(syncStatus = SyncStatus.PENDING_DELETE))
        } else {
            cardDao.deleteCard(card.id)
        }
        deckDao.updateCardCount(card.deckId)
    }

    suspend fun getReviewCards(deckId: Long): List<CardEntity> {
        return cardDao.getReviewCards(deckId)
    }

    suspend fun submitReview(card: CardEntity, quality: Int): CardEntity {
        val updated = SM2Algorithm.applyToCard(card, quality).copy(
            syncStatus = SyncStatus.PENDING_UPLOAD,
        )
        cardDao.updateCard(updated)
        return updated
    }

    suspend fun getTotalReviewCount(): Int = cardDao.getTotalReviewCount()

    suspend fun getLearnedCardCount(): Int = cardDao.getLearnedCardCount()
}
```

- [ ] **Step 4: Build and verify**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
./gradlew assembleDebug
```

- [ ] **Step 5: Commit**

```bash
git add app/src/main/java/com/example/memomind/data/repository/
git commit -m "feat(android): add Auth, Deck, Card repositories"
```

---

### Task 7: ViewModels

**Files:**
- Create: `app/src/main/java/com/example/memomind/ui/auth/AuthViewModel.kt`
- Create: `app/src/main/java/com/example/memomind/ui/home/HomeViewModel.kt`
- Create: `app/src/main/java/com/example/memomind/ui/deck/DeckViewModel.kt`
- Create: `app/src/main/java/com/example/memomind/ui/review/ReviewViewModel.kt`
- Create: `app/src/main/java/com/example/memomind/ui/stats/StatsViewModel.kt`

- [ ] **Step 1: Create AuthViewModel**

Create `app/src/main/java/com/example/memomind/ui/auth/AuthViewModel.kt`:
```kotlin
package com.example.memomind.ui.auth

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.memomind.data.repository.AuthRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import javax.inject.Inject

data class AuthUiState(
    val isLoading: Boolean = false,
    val error: String? = null,
    val isLoginMode: Boolean = true,
)

@HiltViewModel
class AuthViewModel @Inject constructor(
    private val authRepository: AuthRepository,
) : ViewModel() {

    private val _uiState = MutableStateFlow(AuthUiState())
    val uiState: StateFlow<AuthUiState> = _uiState.asStateFlow()

    val isLoggedIn: Flow<Boolean> = authRepository.isLoggedIn

    fun login(email: String, password: String, onSuccess: () -> Unit) {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, error = null) }
            authRepository.login(email, password)
                .onSuccess {
                    _uiState.update { it.copy(isLoading = false) }
                    onSuccess()
                }
                .onFailure { e ->
                    _uiState.update { it.copy(isLoading = false, error = e.message) }
                }
        }
    }

    fun register(name: String, email: String, password: String, onSuccess: () -> Unit) {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, error = null) }
            authRepository.register(name, email, password)
                .onSuccess {
                    _uiState.update { it.copy(isLoading = false) }
                    onSuccess()
                }
                .onFailure { e ->
                    _uiState.update { it.copy(isLoading = false, error = e.message) }
                }
        }
    }

    fun toggleMode() {
        _uiState.update { it.copy(isLoginMode = !it.isLoginMode, error = null) }
    }

    fun clearError() {
        _uiState.update { it.copy(error = null) }
    }
}
```

- [ ] **Step 2: Create HomeViewModel**

Create `app/src/main/java/com/example/memomind/ui/home/HomeViewModel.kt`:
```kotlin
package com.example.memomind.ui.home

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.memomind.data.local.entity.DeckEntity
import com.example.memomind.data.repository.AuthRepository
import com.example.memomind.data.repository.CardRepository
import com.example.memomind.data.repository.DeckRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import javax.inject.Inject

data class HomeUiState(
    val userName: String = "",
    val totalReviewCount: Int = 0,
    val showCreateDialog: Boolean = false,
)

@HiltViewModel
class HomeViewModel @Inject constructor(
    private val deckRepository: DeckRepository,
    private val cardRepository: CardRepository,
    private val authRepository: AuthRepository,
) : ViewModel() {

    val decks: Flow<List<DeckEntity>> = deckRepository.getAllDecks()

    private val _uiState = MutableStateFlow(HomeUiState())
    val uiState: StateFlow<HomeUiState> = _uiState.asStateFlow()

    init {
        loadUserInfo()
    }

    private fun loadUserInfo() {
        viewModelScope.launch {
            val name = authRepository.getUserName() ?: "User"
            val reviewCount = cardRepository.getTotalReviewCount()
            _uiState.update { it.copy(userName = name, totalReviewCount = reviewCount) }
        }
    }

    fun refreshReviewCount() {
        viewModelScope.launch {
            val count = cardRepository.getTotalReviewCount()
            _uiState.update { it.copy(totalReviewCount = count) }
        }
    }

    fun createDeck(name: String, description: String) {
        viewModelScope.launch {
            deckRepository.createDeck(name, description)
            _uiState.update { it.copy(showCreateDialog = false) }
        }
    }

    fun deleteDeck(deck: DeckEntity) {
        viewModelScope.launch {
            deckRepository.deleteDeck(deck)
        }
    }

    fun showCreateDialog() {
        _uiState.update { it.copy(showCreateDialog = true) }
    }

    fun hideCreateDialog() {
        _uiState.update { it.copy(showCreateDialog = false) }
    }

    fun logout(onLoggedOut: () -> Unit) {
        viewModelScope.launch {
            authRepository.logout()
            onLoggedOut()
        }
    }
}
```

- [ ] **Step 3: Create DeckViewModel**

Create `app/src/main/java/com/example/memomind/ui/deck/DeckViewModel.kt`:
```kotlin
package com.example.memomind.ui.deck

import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.memomind.data.local.entity.CardEntity
import com.example.memomind.data.local.entity.DeckEntity
import com.example.memomind.data.repository.CardRepository
import com.example.memomind.data.repository.DeckRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import javax.inject.Inject

data class DeckDetailUiState(
    val deck: DeckEntity? = null,
    val reviewCount: Int = 0,
)

@HiltViewModel
class DeckViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val deckRepository: DeckRepository,
    private val cardRepository: CardRepository,
) : ViewModel() {

    private val deckId: Long = savedStateHandle.get<Long>("deckId") ?: 0L

    val cards: Flow<List<CardEntity>> = cardRepository.getCardsByDeck(deckId)

    private val _uiState = MutableStateFlow(DeckDetailUiState())
    val uiState: StateFlow<DeckDetailUiState> = _uiState.asStateFlow()

    init {
        loadDeck()
    }

    private fun loadDeck() {
        viewModelScope.launch {
            val deck = deckRepository.getDeckById(deckId)
            val reviewCount = cardRepository.getReviewCards(deckId).size
            _uiState.update { it.copy(deck = deck, reviewCount = reviewCount) }
        }
    }

    fun addCard(front: String, back: String) {
        viewModelScope.launch {
            cardRepository.createCard(deckId, front, back)
            loadDeck()
        }
    }

    fun updateCard(card: CardEntity, front: String, back: String) {
        viewModelScope.launch {
            cardRepository.updateCard(card.copy(front = front, back = back))
        }
    }

    fun deleteCard(card: CardEntity) {
        viewModelScope.launch {
            cardRepository.deleteCard(card)
            loadDeck()
        }
    }

    fun updateDeck(name: String, description: String) {
        viewModelScope.launch {
            val deck = _uiState.value.deck ?: return@launch
            deckRepository.updateDeck(deck.copy(name = name, description = description))
            loadDeck()
        }
    }

    fun refreshReviewCount() {
        viewModelScope.launch {
            val count = cardRepository.getReviewCards(deckId).size
            _uiState.update { it.copy(reviewCount = count) }
        }
    }
}
```

- [ ] **Step 4: Create ReviewViewModel**

Create `app/src/main/java/com/example/memomind/ui/review/ReviewViewModel.kt`:
```kotlin
package com.example.memomind.ui.review

import android.app.Application
import android.speech.tts.TextToSpeech
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.memomind.data.local.entity.CardEntity
import com.example.memomind.data.repository.CardRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import java.util.Locale
import javax.inject.Inject

data class ReviewUiState(
    val cards: List<CardEntity> = emptyList(),
    val currentIndex: Int = 0,
    val isFlipped: Boolean = false,
    val isCompleted: Boolean = false,
    val totalCards: Int = 0,
    val reviewedCount: Int = 0,
)

@HiltViewModel
class ReviewViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val cardRepository: CardRepository,
    private val app: Application,
) : ViewModel() {

    private val deckId: Long = savedStateHandle.get<Long>("deckId") ?: 0L

    private val _uiState = MutableStateFlow(ReviewUiState())
    val uiState: StateFlow<ReviewUiState> = _uiState.asStateFlow()

    private var tts: TextToSpeech? = null

    init {
        loadReviewCards()
        initTts()
    }

    private fun initTts() {
        tts = TextToSpeech(app) { status ->
            if (status == TextToSpeech.SUCCESS) {
                tts?.language = Locale.US
            }
        }
    }

    private fun loadReviewCards() {
        viewModelScope.launch {
            val cards = cardRepository.getReviewCards(deckId)
            _uiState.update {
                it.copy(
                    cards = cards,
                    totalCards = cards.size,
                    currentIndex = 0,
                    isFlipped = false,
                    isCompleted = cards.isEmpty(),
                )
            }
        }
    }

    fun flipCard() {
        _uiState.update { it.copy(isFlipped = !it.isFlipped) }
    }

    fun submitReview(quality: Int) {
        viewModelScope.launch {
            val state = _uiState.value
            val currentCard = state.cards.getOrNull(state.currentIndex) ?: return@launch

            cardRepository.submitReview(currentCard, quality)

            val nextIndex = state.currentIndex + 1
            if (nextIndex >= state.cards.size) {
                _uiState.update {
                    it.copy(isCompleted = true, reviewedCount = state.reviewedCount + 1)
                }
            } else {
                _uiState.update {
                    it.copy(
                        currentIndex = nextIndex,
                        isFlipped = false,
                        reviewedCount = state.reviewedCount + 1,
                    )
                }
            }
        }
    }

    fun speak(text: String) {
        tts?.speak(text, TextToSpeech.QUEUE_FLUSH, null, null)
    }

    override fun onCleared() {
        tts?.stop()
        tts?.shutdown()
        super.onCleared()
    }
}
```

- [ ] **Step 5: Create StatsViewModel**

Create `app/src/main/java/com/example/memomind/ui/stats/StatsViewModel.kt`:
```kotlin
package com.example.memomind.ui.stats

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.memomind.data.local.entity.DeckEntity
import com.example.memomind.data.repository.CardRepository
import com.example.memomind.data.repository.DeckRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import javax.inject.Inject

data class StatsUiState(
    val totalDecks: Int = 0,
    val totalCards: Int = 0,
    val learnedCards: Int = 0,
    val dueToday: Int = 0,
)

@HiltViewModel
class StatsViewModel @Inject constructor(
    private val deckRepository: DeckRepository,
    private val cardRepository: CardRepository,
) : ViewModel() {

    private val _uiState = MutableStateFlow(StatsUiState())
    val uiState: StateFlow<StatsUiState> = _uiState.asStateFlow()

    init {
        loadStats()
    }

    private fun loadStats() {
        viewModelScope.launch {
            deckRepository.getAllDecks().collect { decks ->
                val totalCards = decks.sumOf { it.cardCount }
                val learnedCards = cardRepository.getLearnedCardCount()
                val dueToday = cardRepository.getTotalReviewCount()
                _uiState.update {
                    StatsUiState(
                        totalDecks = decks.size,
                        totalCards = totalCards,
                        learnedCards = learnedCards,
                        dueToday = dueToday,
                    )
                }
            }
        }
    }
}
```

- [ ] **Step 6: Build and verify**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
./gradlew assembleDebug
```

- [ ] **Step 7: Commit**

```bash
git add app/src/main/java/com/example/memomind/ui/
git commit -m "feat(android): add ViewModels for auth, home, deck, review, stats"
```

---

### Task 8: UI Screens - Auth

**Files:**
- Create: `app/src/main/java/com/example/memomind/ui/auth/AuthScreen.kt`

- [ ] **Step 1: Create AuthScreen**

Create `app/src/main/java/com/example/memomind/ui/auth/AuthScreen.kt`:
```kotlin
package com.example.memomind.ui.auth

import androidx.compose.animation.AnimatedVisibility
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Email
import androidx.compose.material.icons.filled.Lock
import androidx.compose.material.icons.filled.Person
import androidx.compose.material.icons.filled.Visibility
import androidx.compose.material.icons.filled.VisibilityOff
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.text.input.VisualTransformation
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel

@Composable
fun AuthScreen(
    onAuthSuccess: () -> Unit,
    viewModel: AuthViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsState()

    var name by remember { mutableStateOf("") }
    var email by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    var passwordVisible by remember { mutableStateOf(false) }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(32.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {
        Text(
            text = "MemoMind",
            style = MaterialTheme.typography.headlineLarge,
            color = MaterialTheme.colorScheme.primary,
        )

        Text(
            text = "Học thông minh, nhớ lâu hơn",
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant,
        )

        Spacer(modifier = Modifier.height(48.dp))

        Text(
            text = if (uiState.isLoginMode) "Đăng nhập" else "Đăng ký",
            style = MaterialTheme.typography.headlineMedium,
        )

        Spacer(modifier = Modifier.height(24.dp))

        AnimatedVisibility(visible = !uiState.isLoginMode) {
            OutlinedTextField(
                value = name,
                onValueChange = { name = it },
                label = { Text("Họ tên") },
                leadingIcon = { Icon(Icons.Default.Person, contentDescription = null) },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true,
            )
        }

        if (!uiState.isLoginMode) Spacer(modifier = Modifier.height(12.dp))

        OutlinedTextField(
            value = email,
            onValueChange = { email = it },
            label = { Text("Email") },
            leadingIcon = { Icon(Icons.Default.Email, contentDescription = null) },
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email),
            modifier = Modifier.fillMaxWidth(),
            singleLine = true,
        )

        Spacer(modifier = Modifier.height(12.dp))

        OutlinedTextField(
            value = password,
            onValueChange = { password = it },
            label = { Text("Mật khẩu") },
            leadingIcon = { Icon(Icons.Default.Lock, contentDescription = null) },
            trailingIcon = {
                IconButton(onClick = { passwordVisible = !passwordVisible }) {
                    Icon(
                        if (passwordVisible) Icons.Default.Visibility else Icons.Default.VisibilityOff,
                        contentDescription = null,
                    )
                }
            },
            visualTransformation = if (passwordVisible) VisualTransformation.None else PasswordVisualTransformation(),
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password),
            modifier = Modifier.fillMaxWidth(),
            singleLine = true,
        )

        uiState.error?.let { error ->
            Spacer(modifier = Modifier.height(8.dp))
            Text(
                text = error,
                color = MaterialTheme.colorScheme.error,
                style = MaterialTheme.typography.bodySmall,
                textAlign = TextAlign.Center,
            )
        }

        Spacer(modifier = Modifier.height(24.dp))

        Button(
            onClick = {
                if (uiState.isLoginMode) {
                    viewModel.login(email, password, onAuthSuccess)
                } else {
                    viewModel.register(name, email, password, onAuthSuccess)
                }
            },
            modifier = Modifier
                .fillMaxWidth()
                .height(50.dp),
            enabled = !uiState.isLoading,
        ) {
            if (uiState.isLoading) {
                CircularProgressIndicator(
                    modifier = Modifier.size(24.dp),
                    color = MaterialTheme.colorScheme.onPrimary,
                )
            } else {
                Text(if (uiState.isLoginMode) "Đăng nhập" else "Đăng ký")
            }
        }

        Spacer(modifier = Modifier.height(16.dp))

        TextButton(onClick = { viewModel.toggleMode() }) {
            Text(
                if (uiState.isLoginMode) "Chưa có tài khoản? Đăng ký"
                else "Đã có tài khoản? Đăng nhập"
            )
        }
    }
}
```

- [ ] **Step 2: Commit**

```bash
git add app/src/main/java/com/example/memomind/ui/auth/AuthScreen.kt
git commit -m "feat(android): add AuthScreen with login/register UI"
```

---

### Task 9: UI Screens - Home

**Files:**
- Create: `app/src/main/java/com/example/memomind/ui/home/HomeScreen.kt`

- [ ] **Step 1: Create HomeScreen**

Create `app/src/main/java/com/example/memomind/ui/home/HomeScreen.kt`:
```kotlin
package com.example.memomind.ui.home

import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel
import com.example.memomind.data.local.entity.DeckEntity

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun HomeScreen(
    onDeckClick: (Long) -> Unit,
    onStatsClick: () -> Unit,
    onLogout: () -> Unit,
    viewModel: HomeViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsState()
    val decks by viewModel.decks.collectAsState(initial = emptyList())

    LaunchedEffect(Unit) { viewModel.refreshReviewCount() }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("MemoMind") },
                actions = {
                    IconButton(onClick = onStatsClick) {
                        Icon(Icons.Default.BarChart, contentDescription = "Thống kê")
                    }
                    IconButton(onClick = { viewModel.logout(onLogout) }) {
                        Icon(Icons.Default.Logout, contentDescription = "Đăng xuất")
                    }
                },
            )
        },
        floatingActionButton = {
            FloatingActionButton(onClick = { viewModel.showCreateDialog() }) {
                Icon(Icons.Default.Add, contentDescription = "Tạo bộ thẻ")
            }
        },
    ) { padding ->
        Column(modifier = Modifier.padding(padding)) {
            // Review summary card
            Card(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(16.dp),
                colors = CardDefaults.cardColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer,
                ),
            ) {
                Column(modifier = Modifier.padding(16.dp)) {
                    Text(
                        text = "Xin chào, ${uiState.userName}!",
                        style = MaterialTheme.typography.titleLarge,
                    )
                    Spacer(modifier = Modifier.height(4.dp))
                    Text(
                        text = if (uiState.totalReviewCount > 0) {
                            "Bạn có ${uiState.totalReviewCount} thẻ cần ôn tập hôm nay"
                        } else {
                            "Tuyệt vời! Không có thẻ nào cần ôn tập"
                        },
                        style = MaterialTheme.typography.bodyMedium,
                        color = MaterialTheme.colorScheme.onPrimaryContainer,
                    )
                }
            }

            // Deck list
            if (decks.isEmpty()) {
                Box(
                    modifier = Modifier
                        .fillMaxSize()
                        .padding(32.dp),
                    contentAlignment = Alignment.Center,
                ) {
                    Column(horizontalAlignment = Alignment.CenterHorizontally) {
                        Icon(
                            Icons.Default.LibraryBooks,
                            contentDescription = null,
                            modifier = Modifier.size(64.dp),
                            tint = MaterialTheme.colorScheme.onSurfaceVariant,
                        )
                        Spacer(modifier = Modifier.height(16.dp))
                        Text(
                            "Chưa có bộ thẻ nào",
                            style = MaterialTheme.typography.bodyLarge,
                            color = MaterialTheme.colorScheme.onSurfaceVariant,
                        )
                        Text(
                            "Nhấn + để tạo bộ thẻ đầu tiên",
                            style = MaterialTheme.typography.bodyMedium,
                            color = MaterialTheme.colorScheme.onSurfaceVariant,
                        )
                    }
                }
            } else {
                LazyColumn(
                    contentPadding = PaddingValues(horizontal = 16.dp),
                    verticalArrangement = Arrangement.spacedBy(8.dp),
                ) {
                    items(decks, key = { it.id }) { deck ->
                        DeckItem(
                            deck = deck,
                            onClick = { onDeckClick(deck.id) },
                            onDelete = { viewModel.deleteDeck(deck) },
                        )
                    }
                }
            }
        }
    }

    // Create deck dialog
    if (uiState.showCreateDialog) {
        CreateDeckDialog(
            onDismiss = { viewModel.hideCreateDialog() },
            onCreate = { name, desc -> viewModel.createDeck(name, desc) },
        )
    }
}

@Composable
private fun DeckItem(
    deck: DeckEntity,
    onClick: () -> Unit,
    onDelete: () -> Unit,
) {
    var showDeleteDialog by remember { mutableStateOf(false) }

    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable(onClick = onClick),
    ) {
        Row(
            modifier = Modifier
                .padding(16.dp)
                .fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = deck.name,
                    style = MaterialTheme.typography.titleMedium,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis,
                )
                if (deck.description.isNotBlank()) {
                    Text(
                        text = deck.description,
                        style = MaterialTheme.typography.bodySmall,
                        color = MaterialTheme.colorScheme.onSurfaceVariant,
                        maxLines = 1,
                        overflow = TextOverflow.Ellipsis,
                    )
                }
                Text(
                    text = "${deck.cardCount} thẻ",
                    style = MaterialTheme.typography.labelSmall,
                    color = MaterialTheme.colorScheme.primary,
                )
            }
            IconButton(onClick = { showDeleteDialog = true }) {
                Icon(
                    Icons.Default.Delete,
                    contentDescription = "Xóa",
                    tint = MaterialTheme.colorScheme.error,
                )
            }
        }
    }

    if (showDeleteDialog) {
        AlertDialog(
            onDismissRequest = { showDeleteDialog = false },
            title = { Text("Xóa bộ thẻ") },
            text = { Text("Bạn có chắc muốn xóa \"${deck.name}\"? Tất cả thẻ trong bộ sẽ bị xóa.") },
            confirmButton = {
                TextButton(onClick = { onDelete(); showDeleteDialog = false }) {
                    Text("Xóa", color = MaterialTheme.colorScheme.error)
                }
            },
            dismissButton = {
                TextButton(onClick = { showDeleteDialog = false }) { Text("Hủy") }
            },
        )
    }
}

@Composable
private fun CreateDeckDialog(
    onDismiss: () -> Unit,
    onCreate: (String, String) -> Unit,
) {
    var name by remember { mutableStateOf("") }
    var description by remember { mutableStateOf("") }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("Tạo bộ thẻ mới") },
        text = {
            Column {
                OutlinedTextField(
                    value = name,
                    onValueChange = { name = it },
                    label = { Text("Tên bộ thẻ") },
                    singleLine = true,
                    modifier = Modifier.fillMaxWidth(),
                )
                Spacer(modifier = Modifier.height(8.dp))
                OutlinedTextField(
                    value = description,
                    onValueChange = { description = it },
                    label = { Text("Mô tả (tùy chọn)") },
                    modifier = Modifier.fillMaxWidth(),
                )
            }
        },
        confirmButton = {
            TextButton(
                onClick = { if (name.isNotBlank()) onCreate(name, description) },
                enabled = name.isNotBlank(),
            ) { Text("Tạo") }
        },
        dismissButton = {
            TextButton(onClick = onDismiss) { Text("Hủy") }
        },
    )
}
```

- [ ] **Step 2: Commit**

```bash
git add app/src/main/java/com/example/memomind/ui/home/HomeScreen.kt
git commit -m "feat(android): add HomeScreen with deck list and create dialog"
```

---

### Task 10: UI Screens - Deck Detail & Add/Edit Card

**Files:**
- Create: `app/src/main/java/com/example/memomind/ui/deck/DeckDetailScreen.kt`
- Create: `app/src/main/java/com/example/memomind/ui/deck/AddEditCardScreen.kt`

- [ ] **Step 1: Create DeckDetailScreen**

Create `app/src/main/java/com/example/memomind/ui/deck/DeckDetailScreen.kt`:
```kotlin
package com.example.memomind.ui.deck

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel
import com.example.memomind.data.local.entity.CardEntity

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DeckDetailScreen(
    onBack: () -> Unit,
    onStartReview: (Long) -> Unit,
    onAddCard: () -> Unit,
    onEditCard: (Long) -> Unit,
    viewModel: DeckViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsState()
    val cards by viewModel.cards.collectAsState(initial = emptyList())

    LaunchedEffect(Unit) { viewModel.refreshReviewCount() }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(uiState.deck?.name ?: "Bộ thẻ") },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Quay lại")
                    }
                },
            )
        },
        floatingActionButton = {
            FloatingActionButton(onClick = onAddCard) {
                Icon(Icons.Default.Add, contentDescription = "Thêm thẻ")
            }
        },
    ) { padding ->
        Column(modifier = Modifier.padding(padding)) {
            // Review button
            if (uiState.reviewCount > 0) {
                Card(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(16.dp),
                    colors = CardDefaults.cardColors(
                        containerColor = MaterialTheme.colorScheme.primaryContainer,
                    ),
                ) {
                    Row(
                        modifier = Modifier
                            .padding(16.dp)
                            .fillMaxWidth(),
                        verticalAlignment = Alignment.CenterVertically,
                        horizontalArrangement = Arrangement.SpaceBetween,
                    ) {
                        Column {
                            Text(
                                "${uiState.reviewCount} thẻ cần ôn tập",
                                style = MaterialTheme.typography.titleMedium,
                            )
                            Text(
                                "Bắt đầu ôn tập ngay!",
                                style = MaterialTheme.typography.bodySmall,
                            )
                        }
                        Button(onClick = {
                            uiState.deck?.let { onStartReview(it.id) }
                        }) {
                            Icon(Icons.Default.PlayArrow, contentDescription = null)
                            Spacer(modifier = Modifier.width(4.dp))
                            Text("Ôn tập")
                        }
                    }
                }
            }

            // Card list
            if (cards.isEmpty()) {
                Box(
                    modifier = Modifier
                        .fillMaxSize()
                        .padding(32.dp),
                    contentAlignment = Alignment.Center,
                ) {
                    Column(horizontalAlignment = Alignment.CenterHorizontally) {
                        Icon(
                            Icons.Default.NoteAdd,
                            contentDescription = null,
                            modifier = Modifier.size(64.dp),
                            tint = MaterialTheme.colorScheme.onSurfaceVariant,
                        )
                        Spacer(modifier = Modifier.height(16.dp))
                        Text("Chưa có thẻ nào", style = MaterialTheme.typography.bodyLarge)
                        Text("Nhấn + để thêm thẻ mới", style = MaterialTheme.typography.bodyMedium)
                    }
                }
            } else {
                LazyColumn(
                    contentPadding = PaddingValues(horizontal = 16.dp),
                    verticalArrangement = Arrangement.spacedBy(8.dp),
                ) {
                    items(cards, key = { it.id }) { card ->
                        CardItem(
                            card = card,
                            onEdit = { onEditCard(card.id) },
                            onDelete = { viewModel.deleteCard(card) },
                        )
                    }
                }
            }
        }
    }
}

@Composable
private fun CardItem(
    card: CardEntity,
    onEdit: () -> Unit,
    onDelete: () -> Unit,
) {
    var showDeleteDialog by remember { mutableStateOf(false) }

    Card(modifier = Modifier.fillMaxWidth()) {
        Row(
            modifier = Modifier
                .padding(16.dp)
                .fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = card.front,
                    style = MaterialTheme.typography.bodyLarge,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis,
                )
                Text(
                    text = card.back,
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurfaceVariant,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis,
                )
            }
            IconButton(onClick = onEdit) {
                Icon(Icons.Default.Edit, contentDescription = "Sửa")
            }
            IconButton(onClick = { showDeleteDialog = true }) {
                Icon(Icons.Default.Delete, contentDescription = "Xóa", tint = MaterialTheme.colorScheme.error)
            }
        }
    }

    if (showDeleteDialog) {
        AlertDialog(
            onDismissRequest = { showDeleteDialog = false },
            title = { Text("Xóa thẻ") },
            text = { Text("Bạn có chắc muốn xóa thẻ này?") },
            confirmButton = {
                TextButton(onClick = { onDelete(); showDeleteDialog = false }) {
                    Text("Xóa", color = MaterialTheme.colorScheme.error)
                }
            },
            dismissButton = {
                TextButton(onClick = { showDeleteDialog = false }) { Text("Hủy") }
            },
        )
    }
}
```

- [ ] **Step 2: Create AddEditCardScreen**

Create `app/src/main/java/com/example/memomind/ui/deck/AddEditCardScreen.kt`:
```kotlin
package com.example.memomind.ui.deck

import android.speech.tts.TextToSpeech
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material.icons.filled.VolumeUp
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import java.util.Locale

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun AddEditCardScreen(
    isEdit: Boolean = false,
    initialFront: String = "",
    initialBack: String = "",
    onSave: (String, String) -> Unit,
    onBack: () -> Unit,
) {
    var front by remember { mutableStateOf(initialFront) }
    var back by remember { mutableStateOf(initialBack) }

    val context = LocalContext.current
    var tts by remember { mutableStateOf<TextToSpeech?>(null) }

    DisposableEffect(Unit) {
        tts = TextToSpeech(context) { status ->
            if (status == TextToSpeech.SUCCESS) {
                tts?.language = Locale.US
            }
        }
        onDispose {
            tts?.stop()
            tts?.shutdown()
        }
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(if (isEdit) "Sửa thẻ" else "Thêm thẻ mới") },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Quay lại")
                    }
                },
            )
        },
    ) { padding ->
        Column(
            modifier = Modifier
                .padding(padding)
                .padding(16.dp)
                .fillMaxSize(),
        ) {
            OutlinedTextField(
                value = front,
                onValueChange = { front = it },
                label = { Text("Mặt trước (từ/câu hỏi)") },
                modifier = Modifier.fillMaxWidth(),
                trailingIcon = {
                    if (front.isNotBlank()) {
                        IconButton(onClick = {
                            tts?.speak(front, TextToSpeech.QUEUE_FLUSH, null, null)
                        }) {
                            Icon(Icons.Default.VolumeUp, contentDescription = "Phát âm")
                        }
                    }
                },
                minLines = 3,
            )

            Spacer(modifier = Modifier.height(16.dp))

            OutlinedTextField(
                value = back,
                onValueChange = { back = it },
                label = { Text("Mặt sau (đáp án/nghĩa)") },
                modifier = Modifier.fillMaxWidth(),
                trailingIcon = {
                    if (back.isNotBlank()) {
                        IconButton(onClick = {
                            tts?.speak(back, TextToSpeech.QUEUE_FLUSH, null, null)
                        }) {
                            Icon(Icons.Default.VolumeUp, contentDescription = "Phát âm")
                        }
                    }
                },
                minLines = 3,
            )

            Spacer(modifier = Modifier.height(24.dp))

            Button(
                onClick = {
                    if (front.isNotBlank() && back.isNotBlank()) {
                        onSave(front, back)
                        onBack()
                    }
                },
                modifier = Modifier
                    .fillMaxWidth()
                    .height(50.dp),
                enabled = front.isNotBlank() && back.isNotBlank(),
            ) {
                Text(if (isEdit) "Lưu thay đổi" else "Thêm thẻ")
            }
        }
    }
}
```

- [ ] **Step 3: Commit**

```bash
git add app/src/main/java/com/example/memomind/ui/deck/
git commit -m "feat(android): add DeckDetailScreen and AddEditCardScreen"
```

---

### Task 11: UI Screens - Review & Stats

**Files:**
- Create: `app/src/main/java/com/example/memomind/ui/review/ReviewScreen.kt`
- Create: `app/src/main/java/com/example/memomind/ui/stats/StatsScreen.kt`

- [ ] **Step 1: Create ReviewScreen**

Create `app/src/main/java/com/example/memomind/ui/review/ReviewScreen.kt`:
```kotlin
package com.example.memomind.ui.review

import androidx.compose.animation.core.animateFloatAsState
import androidx.compose.animation.core.tween
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material.icons.filled.VolumeUp
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.graphicsLayer
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ReviewScreen(
    onBack: () -> Unit,
    viewModel: ReviewViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsState()

    Scaffold(
        topBar = {
            TopAppBar(
                title = {
                    Text("Ôn tập ${uiState.reviewedCount}/${uiState.totalCards}")
                },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Quay lại")
                    }
                },
            )
        },
    ) { padding ->
        if (uiState.isCompleted) {
            // Completion screen
            Column(
                modifier = Modifier
                    .padding(padding)
                    .fillMaxSize(),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.Center,
            ) {
                Text(
                    text = "Hoàn thành!",
                    style = MaterialTheme.typography.headlineLarge,
                    color = MaterialTheme.colorScheme.primary,
                )
                Spacer(modifier = Modifier.height(8.dp))
                Text(
                    text = "Bạn đã ôn tập ${uiState.totalCards} thẻ",
                    style = MaterialTheme.typography.bodyLarge,
                )
                Spacer(modifier = Modifier.height(24.dp))
                Button(onClick = onBack) {
                    Text("Quay lại")
                }
            }
        } else {
            val currentCard = uiState.cards.getOrNull(uiState.currentIndex)
            if (currentCard != null) {
                Column(
                    modifier = Modifier
                        .padding(padding)
                        .fillMaxSize()
                        .padding(16.dp),
                    horizontalAlignment = Alignment.CenterHorizontally,
                ) {
                    // Progress
                    LinearProgressIndicator(
                        progress = {
                            if (uiState.totalCards > 0) {
                                uiState.reviewedCount.toFloat() / uiState.totalCards
                            } else 0f
                        },
                        modifier = Modifier.fillMaxWidth(),
                    )

                    Spacer(modifier = Modifier.height(24.dp))

                    // Flashcard
                    val rotation by animateFloatAsState(
                        targetValue = if (uiState.isFlipped) 180f else 0f,
                        animationSpec = tween(400),
                        label = "flip",
                    )

                    Card(
                        modifier = Modifier
                            .fillMaxWidth()
                            .height(300.dp)
                            .graphicsLayer {
                                rotationY = rotation
                                cameraDistance = 12f * density
                            }
                            .clickable { viewModel.flipCard() },
                        colors = CardDefaults.cardColors(
                            containerColor = if (rotation <= 90f) {
                                MaterialTheme.colorScheme.primaryContainer
                            } else {
                                MaterialTheme.colorScheme.tertiaryContainer
                            },
                        ),
                    ) {
                        Box(
                            modifier = Modifier.fillMaxSize(),
                            contentAlignment = Alignment.Center,
                        ) {
                            if (rotation <= 90f) {
                                Column(horizontalAlignment = Alignment.CenterHorizontally) {
                                    Text(
                                        text = currentCard.front,
                                        style = MaterialTheme.typography.headlineMedium,
                                        textAlign = TextAlign.Center,
                                        modifier = Modifier.padding(24.dp),
                                    )
                                    IconButton(onClick = { viewModel.speak(currentCard.front) }) {
                                        Icon(Icons.Default.VolumeUp, contentDescription = "Phát âm")
                                    }
                                }
                            } else {
                                Column(
                                    horizontalAlignment = Alignment.CenterHorizontally,
                                    modifier = Modifier.graphicsLayer { rotationY = 180f },
                                ) {
                                    Text(
                                        text = currentCard.back,
                                        style = MaterialTheme.typography.headlineMedium,
                                        textAlign = TextAlign.Center,
                                        modifier = Modifier.padding(24.dp),
                                    )
                                    IconButton(onClick = { viewModel.speak(currentCard.back) }) {
                                        Icon(Icons.Default.VolumeUp, contentDescription = "Phát âm")
                                    }
                                }
                            }
                        }
                    }

                    Spacer(modifier = Modifier.height(8.dp))

                    Text(
                        text = if (!uiState.isFlipped) "Nhấn thẻ để lật" else "Chọn mức độ nhớ",
                        style = MaterialTheme.typography.bodyMedium,
                        color = MaterialTheme.colorScheme.onSurfaceVariant,
                    )

                    Spacer(modifier = Modifier.height(16.dp))

                    // Quality buttons (only show when flipped)
                    if (uiState.isFlipped) {
                        Column(
                            verticalArrangement = Arrangement.spacedBy(8.dp),
                        ) {
                            Row(
                                modifier = Modifier.fillMaxWidth(),
                                horizontalArrangement = Arrangement.spacedBy(8.dp),
                            ) {
                                QualityButton(
                                    quality = 0,
                                    label = "Không nhớ",
                                    color = MaterialTheme.colorScheme.error,
                                    modifier = Modifier.weight(1f),
                                    onClick = { viewModel.submitReview(0) },
                                )
                                QualityButton(
                                    quality = 1,
                                    label = "Mơ hồ",
                                    color = MaterialTheme.colorScheme.error,
                                    modifier = Modifier.weight(1f),
                                    onClick = { viewModel.submitReview(1) },
                                )
                            }
                            Row(
                                modifier = Modifier.fillMaxWidth(),
                                horizontalArrangement = Arrangement.spacedBy(8.dp),
                            ) {
                                QualityButton(
                                    quality = 3,
                                    label = "Khó",
                                    color = MaterialTheme.colorScheme.tertiary,
                                    modifier = Modifier.weight(1f),
                                    onClick = { viewModel.submitReview(3) },
                                )
                                QualityButton(
                                    quality = 4,
                                    label = "Tốt",
                                    color = MaterialTheme.colorScheme.secondary,
                                    modifier = Modifier.weight(1f),
                                    onClick = { viewModel.submitReview(4) },
                                )
                                QualityButton(
                                    quality = 5,
                                    label = "Dễ",
                                    color = MaterialTheme.colorScheme.primary,
                                    modifier = Modifier.weight(1f),
                                    onClick = { viewModel.submitReview(5) },
                                )
                            }
                        }
                    }
                }
            }
        }
    }
}

@Composable
private fun QualityButton(
    quality: Int,
    label: String,
    color: androidx.compose.ui.graphics.Color,
    modifier: Modifier = Modifier,
    onClick: () -> Unit,
) {
    OutlinedButton(
        onClick = onClick,
        modifier = modifier.height(48.dp),
        colors = ButtonDefaults.outlinedButtonColors(contentColor = color),
    ) {
        Text(label, style = MaterialTheme.typography.labelLarge)
    }
}
```

- [ ] **Step 2: Create StatsScreen**

Create `app/src/main/java/com/example/memomind/ui/stats/StatsScreen.kt`:
```kotlin
package com.example.memomind.ui.stats

import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun StatsScreen(
    onBack: () -> Unit,
    viewModel: StatsViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsState()

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Thống kê") },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Quay lại")
                    }
                },
            )
        },
    ) { padding ->
        Column(
            modifier = Modifier
                .padding(padding)
                .padding(16.dp)
                .fillMaxSize(),
            verticalArrangement = Arrangement.spacedBy(16.dp),
        ) {
            Text(
                text = "Tổng quan học tập",
                style = MaterialTheme.typography.headlineMedium,
            )

            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.spacedBy(12.dp),
            ) {
                StatCard(
                    icon = Icons.Default.LibraryBooks,
                    label = "Bộ thẻ",
                    value = "${uiState.totalDecks}",
                    modifier = Modifier.weight(1f),
                )
                StatCard(
                    icon = Icons.Default.CreditCard,
                    label = "Tổng thẻ",
                    value = "${uiState.totalCards}",
                    modifier = Modifier.weight(1f),
                )
            }

            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.spacedBy(12.dp),
            ) {
                StatCard(
                    icon = Icons.Default.CheckCircle,
                    label = "Đã học",
                    value = "${uiState.learnedCards}",
                    modifier = Modifier.weight(1f),
                )
                StatCard(
                    icon = Icons.Default.Schedule,
                    label = "Cần ôn hôm nay",
                    value = "${uiState.dueToday}",
                    modifier = Modifier.weight(1f),
                )
            }

            // Progress
            if (uiState.totalCards > 0) {
                Spacer(modifier = Modifier.height(8.dp))
                Text("Tiến độ học tập", style = MaterialTheme.typography.titleMedium)
                LinearProgressIndicator(
                    progress = {
                        uiState.learnedCards.toFloat() / uiState.totalCards
                    },
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(12.dp),
                )
                Text(
                    text = "${(uiState.learnedCards * 100f / uiState.totalCards).toInt()}% hoàn thành",
                    style = MaterialTheme.typography.bodySmall,
                    color = MaterialTheme.colorScheme.onSurfaceVariant,
                )
            }
        }
    }
}

@Composable
private fun StatCard(
    icon: ImageVector,
    label: String,
    value: String,
    modifier: Modifier = Modifier,
) {
    Card(modifier = modifier) {
        Column(
            modifier = Modifier
                .padding(16.dp)
                .fillMaxWidth(),
            horizontalAlignment = Alignment.CenterHorizontally,
        ) {
            Icon(
                icon,
                contentDescription = null,
                tint = MaterialTheme.colorScheme.primary,
                modifier = Modifier.size(32.dp),
            )
            Spacer(modifier = Modifier.height(8.dp))
            Text(
                text = value,
                style = MaterialTheme.typography.headlineMedium,
                color = MaterialTheme.colorScheme.primary,
            )
            Text(
                text = label,
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant,
            )
        }
    }
}
```

- [ ] **Step 3: Commit**

```bash
git add app/src/main/java/com/example/memomind/ui/review/ app/src/main/java/com/example/memomind/ui/stats/
git commit -m "feat(android): add ReviewScreen with flip animation and StatsScreen"
```

---

### Task 12: Navigation Graph & Wire Everything

**Files:**
- Create: `app/src/main/java/com/example/memomind/ui/navigation/NavGraph.kt`
- Modify: `app/src/main/java/com/example/memomind/MainActivity.kt`

- [ ] **Step 1: Create NavGraph**

Create `app/src/main/java/com/example/memomind/ui/navigation/NavGraph.kt`:
```kotlin
package com.example.memomind.ui.navigation

import androidx.compose.runtime.*
import androidx.hilt.navigation.compose.hiltViewModel
import androidx.navigation.NavHostController
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.navArgument
import com.example.memomind.ui.auth.AuthScreen
import com.example.memomind.ui.auth.AuthViewModel
import com.example.memomind.ui.deck.AddEditCardScreen
import com.example.memomind.ui.deck.DeckDetailScreen
import com.example.memomind.ui.deck.DeckViewModel
import com.example.memomind.ui.home.HomeScreen
import com.example.memomind.ui.review.ReviewScreen
import com.example.memomind.ui.stats.StatsScreen

sealed class Screen(val route: String) {
    data object Auth : Screen("auth")
    data object Home : Screen("home")
    data object DeckDetail : Screen("deck/{deckId}") {
        fun createRoute(deckId: Long) = "deck/$deckId"
    }
    data object AddCard : Screen("deck/{deckId}/add") {
        fun createRoute(deckId: Long) = "deck/$deckId/add"
    }
    data object EditCard : Screen("deck/{deckId}/edit/{cardId}") {
        fun createRoute(deckId: Long, cardId: Long) = "deck/$deckId/edit/$cardId"
    }
    data object Review : Screen("review/{deckId}") {
        fun createRoute(deckId: Long) = "review/$deckId"
    }
    data object Stats : Screen("stats")
}

@Composable
fun NavGraph(
    navController: NavHostController,
    startDestination: String,
) {
    NavHost(navController = navController, startDestination = startDestination) {

        composable(Screen.Auth.route) {
            AuthScreen(
                onAuthSuccess = {
                    navController.navigate(Screen.Home.route) {
                        popUpTo(Screen.Auth.route) { inclusive = true }
                    }
                },
            )
        }

        composable(Screen.Home.route) {
            HomeScreen(
                onDeckClick = { deckId ->
                    navController.navigate(Screen.DeckDetail.createRoute(deckId))
                },
                onStatsClick = { navController.navigate(Screen.Stats.route) },
                onLogout = {
                    navController.navigate(Screen.Auth.route) {
                        popUpTo(Screen.Home.route) { inclusive = true }
                    }
                },
            )
        }

        composable(
            route = Screen.DeckDetail.route,
            arguments = listOf(navArgument("deckId") { type = NavType.LongType }),
        ) { backStackEntry ->
            val deckId = backStackEntry.arguments?.getLong("deckId") ?: 0L
            DeckDetailScreen(
                onBack = { navController.popBackStack() },
                onStartReview = { navController.navigate(Screen.Review.createRoute(it)) },
                onAddCard = { navController.navigate(Screen.AddCard.createRoute(deckId)) },
                onEditCard = { cardId ->
                    navController.navigate(Screen.EditCard.createRoute(deckId, cardId))
                },
            )
        }

        composable(
            route = Screen.AddCard.route,
            arguments = listOf(navArgument("deckId") { type = NavType.LongType }),
        ) { backStackEntry ->
            val deckId = backStackEntry.arguments?.getLong("deckId") ?: 0L
            val parentEntry = remember(backStackEntry) {
                navController.getBackStackEntry(Screen.DeckDetail.createRoute(deckId))
            }
            val deckViewModel: DeckViewModel = hiltViewModel(parentEntry)

            AddEditCardScreen(
                onSave = { front, back -> deckViewModel.addCard(front, back) },
                onBack = { navController.popBackStack() },
            )
        }

        composable(
            route = Screen.EditCard.route,
            arguments = listOf(
                navArgument("deckId") { type = NavType.LongType },
                navArgument("cardId") { type = NavType.LongType },
            ),
        ) { backStackEntry ->
            val deckId = backStackEntry.arguments?.getLong("deckId") ?: 0L
            val cardId = backStackEntry.arguments?.getLong("cardId") ?: 0L
            val parentEntry = remember(backStackEntry) {
                navController.getBackStackEntry(Screen.DeckDetail.createRoute(deckId))
            }
            val deckViewModel: DeckViewModel = hiltViewModel(parentEntry)
            val cards by deckViewModel.cards.collectAsState(initial = emptyList())
            val card = cards.find { it.id == cardId }

            if (card != null) {
                AddEditCardScreen(
                    isEdit = true,
                    initialFront = card.front,
                    initialBack = card.back,
                    onSave = { front, back -> deckViewModel.updateCard(card, front, back) },
                    onBack = { navController.popBackStack() },
                )
            }
        }

        composable(
            route = Screen.Review.route,
            arguments = listOf(navArgument("deckId") { type = NavType.LongType }),
        ) {
            ReviewScreen(onBack = { navController.popBackStack() })
        }

        composable(Screen.Stats.route) {
            StatsScreen(onBack = { navController.popBackStack() })
        }
    }
}
```

- [ ] **Step 2: Update MainActivity**

Replace `app/src/main/java/com/example/memomind/MainActivity.kt`:
```kotlin
package com.example.memomind

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.hilt.navigation.compose.hiltViewModel
import androidx.navigation.compose.rememberNavController
import com.example.memomind.ui.auth.AuthViewModel
import com.example.memomind.ui.navigation.NavGraph
import com.example.memomind.ui.navigation.Screen
import com.example.memomind.ui.theme.MemoMindTheme
import dagger.hilt.android.AndroidEntryPoint

@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MemoMindTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background,
                ) {
                    val navController = rememberNavController()
                    val authViewModel: AuthViewModel = hiltViewModel()
                    val isLoggedIn by authViewModel.isLoggedIn.collectAsState(initial = false)

                    val startDestination = if (isLoggedIn) Screen.Home.route else Screen.Auth.route

                    NavGraph(
                        navController = navController,
                        startDestination = startDestination,
                    )
                }
            }
        }
    }
}
```

- [ ] **Step 3: Build and verify**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
./gradlew assembleDebug
```

- [ ] **Step 4: Commit**

```bash
git add app/src/main/java/com/example/memomind/ui/navigation/ app/src/main/java/com/example/memomind/MainActivity.kt
git commit -m "feat(android): add navigation graph and wire all screens"
```

---

### Task 13: WorkManager - Daily Reminder & Sync

**Files:**
- Create: `app/src/main/java/com/example/memomind/worker/DailyReminderWorker.kt`
- Create: `app/src/main/java/com/example/memomind/worker/SyncWorker.kt`
- Modify: `app/src/main/java/com/example/memomind/MemoMindApp.kt`

- [ ] **Step 1: Create DailyReminderWorker**

Create `app/src/main/java/com/example/memomind/worker/DailyReminderWorker.kt`:
```kotlin
package com.example.memomind.worker

import android.app.NotificationChannel
import android.app.NotificationManager
import android.content.Context
import android.os.Build
import androidx.core.app.NotificationCompat
import androidx.hilt.work.HiltWorker
import androidx.work.*
import com.example.memomind.R
import com.example.memomind.data.local.dao.CardDao
import dagger.assisted.Assisted
import dagger.assisted.AssistedInject
import java.util.concurrent.TimeUnit

@HiltWorker
class DailyReminderWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted workerParams: WorkerParameters,
    private val cardDao: CardDao,
) : CoroutineWorker(context, workerParams) {

    companion object {
        const val CHANNEL_ID = "memomind_reminder"
        const val NOTIFICATION_ID = 1001

        fun schedule(context: Context) {
            val request = PeriodicWorkRequestBuilder<DailyReminderWorker>(
                1, TimeUnit.DAYS,
            )
                .setInitialDelay(calculateInitialDelay(), TimeUnit.MILLISECONDS)
                .setConstraints(
                    Constraints.Builder()
                        .setRequiresBatteryNotLow(true)
                        .build()
                )
                .build()

            WorkManager.getInstance(context)
                .enqueueUniquePeriodicWork(
                    "daily_reminder",
                    ExistingPeriodicWorkPolicy.KEEP,
                    request,
                )
        }

        private fun calculateInitialDelay(): Long {
            val now = java.util.Calendar.getInstance()
            val target = java.util.Calendar.getInstance().apply {
                set(java.util.Calendar.HOUR_OF_DAY, 8)
                set(java.util.Calendar.MINUTE, 0)
                set(java.util.Calendar.SECOND, 0)
                if (before(now)) add(java.util.Calendar.DAY_OF_MONTH, 1)
            }
            return target.timeInMillis - now.timeInMillis
        }
    }

    override suspend fun doWork(): Result {
        val reviewCount = cardDao.getTotalReviewCount()
        if (reviewCount > 0) {
            createNotificationChannel()
            showNotification(reviewCount)
        }
        return Result.success()
    }

    private fun createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                CHANNEL_ID,
                "Nhắc nhở ôn tập",
                NotificationManager.IMPORTANCE_DEFAULT,
            ).apply {
                description = "Nhắc nhở ôn tập flashcard hàng ngày"
            }
            val manager = applicationContext.getSystemService(NotificationManager::class.java)
            manager.createNotificationChannel(channel)
        }
    }

    private fun showNotification(count: Int) {
        val notification = NotificationCompat.Builder(applicationContext, CHANNEL_ID)
            .setSmallIcon(android.R.drawable.ic_dialog_info)
            .setContentTitle("MemoMind - Ôn tập")
            .setContentText("Bạn có $count thẻ cần ôn tập hôm nay!")
            .setPriority(NotificationCompat.PRIORITY_DEFAULT)
            .setAutoCancel(true)
            .build()

        val manager = applicationContext.getSystemService(NotificationManager::class.java)
        manager.notify(NOTIFICATION_ID, notification)
    }
}
```

- [ ] **Step 2: Create SyncWorker**

Create `app/src/main/java/com/example/memomind/worker/SyncWorker.kt`:
```kotlin
package com.example.memomind.worker

import android.content.Context
import androidx.hilt.work.HiltWorker
import androidx.work.*
import com.example.memomind.data.local.dao.CardDao
import com.example.memomind.data.local.dao.DeckDao
import com.example.memomind.data.local.entity.SyncStatus
import com.example.memomind.data.remote.ApiService
import com.example.memomind.data.remote.dto.SyncCardItem
import com.example.memomind.data.remote.dto.SyncDeckItem
import com.example.memomind.data.remote.dto.SyncPushRequest
import dagger.assisted.Assisted
import dagger.assisted.AssistedInject
import java.text.SimpleDateFormat
import java.util.*
import java.util.concurrent.TimeUnit

@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted workerParams: WorkerParameters,
    private val api: ApiService,
    private val deckDao: DeckDao,
    private val cardDao: CardDao,
) : CoroutineWorker(context, workerParams) {

    companion object {
        fun schedule(context: Context) {
            val request = PeriodicWorkRequestBuilder<SyncWorker>(
                30, TimeUnit.MINUTES,
            )
                .setConstraints(
                    Constraints.Builder()
                        .setRequiredNetworkType(NetworkType.CONNECTED)
                        .build()
                )
                .build()

            WorkManager.getInstance(context)
                .enqueueUniquePeriodicWork(
                    "sync_worker",
                    ExistingPeriodicWorkPolicy.KEEP,
                    request,
                )
        }
    }

    private val dateFormat = SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'", Locale.US).apply {
        timeZone = TimeZone.getTimeZone("UTC")
    }

    override suspend fun doWork(): Result {
        return try {
            pushChanges()
            Result.success()
        } catch (e: Exception) {
            Result.retry()
        }
    }

    private suspend fun pushChanges() {
        val pendingDecks = deckDao.getPendingUploadDecks()
        val pendingCards = cardDao.getPendingUploadCards()
        val deletedDecks = deckDao.getPendingDeleteDecks()
        val deletedCards = cardDao.getPendingDeleteCards()

        if (pendingDecks.isEmpty() && pendingCards.isEmpty() &&
            deletedDecks.isEmpty() && deletedCards.isEmpty()) return

        val request = SyncPushRequest(
            decks = pendingDecks.map { deck ->
                SyncDeckItem(
                    localId = deck.id,
                    serverId = deck.serverId,
                    name = deck.name,
                    description = deck.description,
                    cardCount = deck.cardCount,
                )
            },
            cards = pendingCards.map { card ->
                SyncCardItem(
                    localId = card.id,
                    serverId = card.serverId,
                    deckServerId = deckDao.getDeckById(card.deckId)?.serverId,
                    front = card.front,
                    back = card.back,
                    easeFactor = card.easeFactor,
                    interval = card.interval,
                    repetitions = card.repetitions,
                    nextReviewDate = dateFormat.format(Date(card.nextReviewDate)),
                    lastReviewDate = card.lastReviewDate?.let { dateFormat.format(Date(it)) },
                )
            },
            deletedDeckIds = deletedDecks.mapNotNull { it.serverId },
            deletedCardIds = deletedCards.mapNotNull { it.serverId },
        )

        val response = api.syncPush(request)
        if (response.isSuccessful) {
            val body = response.body() ?: return

            // Update server IDs for newly created decks
            for (deckResult in body.decks) {
                if (deckResult.localId != null) {
                    val localDeck = deckDao.getDeckById(deckResult.localId) ?: continue
                    deckDao.updateDeck(localDeck.copy(
                        serverId = deckResult._id,
                        syncStatus = SyncStatus.SYNCED,
                    ))
                }
            }

            // Update server IDs for newly created cards
            for (cardResult in body.cards) {
                if (cardResult.localId != null) {
                    val localCard = cardDao.getCardById(cardResult.localId) ?: continue
                    cardDao.updateCard(localCard.copy(
                        serverId = cardResult._id,
                        syncStatus = SyncStatus.SYNCED,
                    ))
                }
            }

            // Mark synced
            for (deck in pendingDecks) {
                deckDao.updateDeck(deck.copy(syncStatus = SyncStatus.SYNCED))
            }
            for (card in pendingCards) {
                cardDao.updateCard(card.copy(syncStatus = SyncStatus.SYNCED))
            }

            // Delete items marked for deletion
            for (deck in deletedDecks) {
                deckDao.deleteDeck(deck.id)
            }
            for (card in deletedCards) {
                cardDao.deleteCard(card.id)
            }
        }
    }
}
```

- [ ] **Step 3: Update MemoMindApp to schedule workers**

Replace `app/src/main/java/com/example/memomind/MemoMindApp.kt`:
```kotlin
package com.example.memomind

import android.app.Application
import androidx.hilt.work.HiltWorkerFactory
import androidx.work.Configuration
import com.example.memomind.worker.DailyReminderWorker
import com.example.memomind.worker.SyncWorker
import dagger.hilt.android.HiltAndroidApp
import javax.inject.Inject

@HiltAndroidApp
class MemoMindApp : Application(), Configuration.Provider {

    @Inject
    lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .build()

    override fun onCreate() {
        super.onCreate()
        DailyReminderWorker.schedule(this)
        SyncWorker.schedule(this)
    }
}
```

- [ ] **Step 4: Build and verify**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
./gradlew assembleDebug
```

- [ ] **Step 5: Commit**

```bash
git add app/src/main/java/com/example/memomind/worker/ app/src/main/java/com/example/memomind/MemoMindApp.kt
git commit -m "feat(android): add WorkManager daily reminder and sync workers"
```

---
