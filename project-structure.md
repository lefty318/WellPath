# Well Path - Project Structure

```
src/
├── assets/              # Static assets like images, icons
├── components/          # Shared/common components
│   ├── layout/         # Layout components
│   ├── forms/          # Reusable form components
│   └── ui/             # UI components like buttons, cards
├── features/           # Feature-based modules
│   ├── assessment/     # User assessment feature
│   ├── dashboard/      # Dashboard and progress tracking
│   ├── planning/       # Wellness plan generation
│   └── profile/        # User profile management
├── hooks/              # Custom React hooks
├── services/           # API and business logic services
│   ├── api/           # API integration
│   ├── analytics/     # Analytics services
│   └── planning/      # Plan generation logic
├── store/             # Redux store configuration
│   ├── slices/        # Redux slices
│   └── middleware/    # Custom middleware
├── styles/            # Global styles and themes
├── types/             # TypeScript type definitions
└── utils/             # Utility functions and helpers

```

## Key Features Implementation

### 1. Assessment Module
- Multi-step assessment form
- Health risk calculation
- Goal setting interface
- Progress tracking setup

### 2. Planning Module
- Plan generation algorithm
- Customization options
- Exercise library
- Nutrition guidelines

### 3. Dashboard Module
- Progress overview
- Health metrics tracking
- Activity logging
- Goal progress visualization

### 4. Profile Module
- User settings
- Preferences management
- Progress history
- Achievement tracking

## Core Components

### Layout Components
- AppLayout
- Sidebar
- Header
- Navigation

### Form Components
- AssessmentForm
- GoalSettingForm
- ProgressUpdateForm
- ProfileForm

### UI Components
- ProgressCard
- MetricDisplay
- ActivityLog
- GoalTracker

## Data Models

### User Profile
```typescript
interface UserProfile {
  id: string;
  name: string;
  age: number;
  gender: string;
  healthMetrics: HealthMetrics;
  preferences: UserPreferences;
  goals: WellnessGoals;
}
```

### Health Assessment
```typescript
interface HealthAssessment {
  physicalHealth: PhysicalMetrics;
  lifestyle: LifestyleFactors;
  nutrition: NutritionProfile;
  mentalWellness: MentalHealthMetrics;
  sleepPatterns: SleepMetrics;
}
```

### Wellness Plan
```typescript
interface WellnessPlan {
  id: string;
  userId: string;
  type: PlanType;
  goals: WellnessGoals[];
  activities: PlannedActivity[];
  nutrition: NutritionPlan;
  schedule: WeeklySchedule;
  progress: ProgressMetrics;
}
```

### Progress Tracking
```typescript
interface ProgressMetrics {
  healthMetrics: HealthMetrics;
  activityLogs: ActivityLog[];
  achievements: Achievement[];
  trends: MetricTrends;
}
```

## State Management

### Redux Slices
- userSlice
- assessmentSlice
- planningSlice
- progressSlice

### Custom Hooks
- useAssessment
- usePlanGeneration
- useProgressTracking
- useHealthMetrics

## Utility Functions

### Data Processing
- calculateHealthRisk
- generateWellnessPlan
- analyzeProgress
- computeMetrics

### Visualization Helpers
- formatChartData
- calculateTrends
- generateReports
- visualizeProgress