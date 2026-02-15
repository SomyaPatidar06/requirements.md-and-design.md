# Design Document

## Overview

Sign-Bridge is implemented as a client-server architecture with a React.js frontend and FastAPI backend, utilizing advanced computer vision and machine learning technologies for real-time sign language recognition and translation. The system employs MediaPipe for hand landmark detection, Qdrant vector database for gesture storage and similarity search, and Web Speech API for bidirectional audio communication.

The architecture prioritizes real-time performance, privacy (only landmark coordinates are transmitted), and accessibility through adaptive user interfaces. The system processes 30-frame gesture sequences at 20 FPS, converting them into 1890-dimensional vectors for efficient similarity matching using cosine distance.

## Architecture

```mermaid
graph TB
    subgraph "Frontend (React.js)"
        UI[User Interface]
        CM[CameraManager]
        MP[MediaPipe Hands]
        WSA[Web Speech API]
        SB[Sentence Builder]
        ES[Emergency Sidebar]
    end
    
    subgraph "Backend (FastAPI)"
        API[REST API Endpoints]
        TE[Translation Engine]
        QU[Qdrant Utils]
    end
    
    subgraph "Data Layer"
        QDB[(Qdrant Vector DB)]
        LB[Local Backup JSON]
    end
    
    UI --> CM
    CM --> MP
    MP --> UI
    UI --> WSA
    UI --> API
    API --> TE
    TE --> QU
    QU --> QDB
    QU --> LB
    
    UI --> SB
    UI --> ES
```

### Component Interaction Flow

1. **Gesture Recognition Flow**: CameraManager → MediaPipe → Normalization → Translation Engine → Qdrant Search → UI Display
2. **Teaching Flow**: UI Input → Recording Buffer → Normalization → Qdrant Storage → Backup Persistence
3. **Speech Flow**: Web Speech API → Transcription → Context Analysis → Smart Replies → Speech Synthesis
4. **Emergency Flow**: Emergency Sidebar → Immediate Speech Output → Visual Flash Effects

## Components and Interfaces

### Frontend Components

#### CameraManager Component
```typescript
interface CameraManagerRef {
  getLandmarks(): number[] | null;
}

interface CameraManagerProps {
  ref: React.RefObject<CameraManagerRef>;
}
```

**Responsibilities:**
- Initialize MediaPipe HandLandmarker with GPU acceleration
- Capture video stream from user's camera
- Process video frames at 20 FPS for hand detection
- Extract 21 hand landmarks per frame
- Normalize landmarks using wrist-centered coordinate system
- Render real-time landmark visualization overlay

**Key Methods:**
- `getLandmarks()`: Returns normalized, flattened landmark array (63 floats)
- `predictWebcam()`: Continuous video processing loop
- `initLandmarker()`: MediaPipe model initialization

#### App Component (Main Controller)
```typescript
interface AppState {
  mode: 'translate' | 'teach';
  userProfile: 'deaf' | 'hard_of_hearing' | null;
  prediction: { label: string; confidence: number };
  sentence: string[];
  speechText: string;
  isListening: boolean;
  isRecording: boolean;
}
```

**Responsibilities:**
- Coordinate all system components
- Manage application state and user interactions
- Handle mode switching between translation and teaching
- Process gesture recognition pipeline
- Manage sentence building and speech synthesis
- Control emergency features and user profiles

#### Landmark Utilities
```typescript
interface LandmarkPoint {
  x: number;
  y: number;
  z: number;
}

function normalizeLandmarks(
  landmarks: LandmarkPoint[], 
  format: 'flat' | 'structured'
): number[] | LandmarkPoint[];
```

**Normalization Algorithm:**
1. Center all landmarks relative to wrist (index 0)
2. Calculate maximum distance from wrist to any landmark
3. Scale all coordinates by inverse of maximum distance
4. Sanitize NaN values to 0.0
5. Flatten to 1D array for transmission

### Backend Components

#### FastAPI Application
```python
class SignSample(BaseModel):
    label: str
    landmarks: List[float]  # 1890 floats (30 frames × 63 coords)

class PredictionRequest(BaseModel):
    landmarks: List[float]  # 1890 floats

class DeleteRequest(BaseModel):
    label: str
```

**API Endpoints:**
- `POST /api/save_sign`: Store new gesture in vector database
- `POST /api/predict_sign`: Search for matching gesture
- `GET /api/signs`: Retrieve all learned gesture labels
- `POST /api/delete_sign`: Remove gesture by label
- `POST /api/reset_memory`: Clear all stored gestures

#### Translation Engine
```python
def search_sign(vector: List[float], limit: int = 1) -> List[ScoredPoint]:
    """
    Perform cosine similarity search in Qdrant database
    Returns scored points with confidence values
    """
    
def save_sign(label: str, vector: List[float]) -> str:
    """
    Store normalized gesture vector with label
    Returns unique point ID
    """
```

**Processing Pipeline:**
1. Receive 1890-dimensional gesture vector
2. Query Qdrant using cosine similarity
3. Filter results by confidence threshold (0.65)
4. Return best match with confidence score
5. Auto-trigger speech synthesis for high confidence (>0.85)

#### Qdrant Database Manager
```python
class QdrantManager:
    COLLECTION_NAME = "sign_language_gestures"
    VECTOR_SIZE = 1890
    DISTANCE_METRIC = Distance.COSINE
    
    def init_qdrant() -> None
    def save_sign(label: str, vector: List[float]) -> str
    def search_sign(vector: List[float], limit: int) -> List[ScoredPoint]
    def reset_collection() -> bool
    def export_to_json() -> None
    def import_from_json() -> None
```

**Database Configuration:**
- In-memory Qdrant instance for performance
- Cosine distance metric for similarity search
- Automatic JSON backup for persistence
- Collection reset and restore capabilities
- Error handling for dimension mismatches

## Data Models

### Gesture Vector Format
```
Gesture Vector (1890 dimensions):
[
  Frame_0: [x1,y1,z1, x2,y2,z2, ..., x21,y21,z21],  // 63 floats
  Frame_1: [x1,y1,z1, x2,y2,z2, ..., x21,y21,z21],  // 63 floats
  ...
  Frame_29: [x1,y1,z1, x2,y2,z2, ..., x21,y21,z21]  // 63 floats
]
Total: 30 frames × 21 landmarks × 3 coordinates = 1890 floats
```

### Hand Landmark Indices (MediaPipe Standard)
```
0: WRIST (normalization center)
1-4: THUMB (CMC, MCP, IP, TIP)
5-8: INDEX_FINGER (MCP, PIP, DIP, TIP)
9-12: MIDDLE_FINGER (MCP, PIP, DIP, TIP)
13-16: RING_FINGER (MCP, PIP, DIP, TIP)
17-20: PINKY (MCP, PIP, DIP, TIP)
```

### User Profile Configuration
```typescript
interface UserProfile {
  type: 'deaf' | 'hard_of_hearing';
  preferences: {
    autoStartTranslation: boolean;
    autoStartSpeechCaption: boolean;
    visualPriority: boolean;
    audioAssist: boolean;
  };
}
```

### Emergency Phrase Database
```typescript
interface EmergencyPhrase {
  id: string;
  text: string;
  priority: 'critical' | 'urgent' | 'informational';
  audioSettings: {
    volume: number;
    rate: number;
    pitch: number;
  };
}
```

### Smart Context Reply System
```typescript
interface ContextKeyword {
  keyword: string;
  replies: string[];
  category: 'question' | 'request' | 'emergency' | 'social';
}

const VOICE_REPLIES: Record<string, string[]> = {
  'eat': ['I am hungry', 'I already ate', 'Not yet'],
  'help': ['Call for help', 'I need a doctor', 'Emergency'],
  'how are you': ['I am good', 'I am tired', 'I am happy'],
  // ... additional context mappings
};
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements to determine which ones are testable as properties.

### Converting EARS to Properties

Based on the prework analysis, I'll convert the testable acceptance criteria into universally quantified properties:

**Property 1: Gesture Vector Consistency**
*For any* hand gesture sequence captured by the system, the resulting vector should have exactly 1890 dimensions (30 frames × 21 landmarks × 3 coordinates) and all missing frames should be zero-padded
**Validates: Requirements 1.3, 1.4, 1.5**

**Property 2: Landmark Normalization Invariance**
*For any* detected hand landmarks, the normalization process should produce scale and position invariant coordinates centered on the wrist, regardless of hand position or distance from camera
**Validates: Requirements 1.2**

**Property 3: Confidence-Based Recognition Behavior**
*For any* gesture similarity search result, only matches with confidence above 0.65 should be accepted, and matches above 0.85 should automatically trigger speech synthesis
**Validates: Requirements 2.2, 2.3**

**Property 4: Search Result Ranking**
*For any* similarity search with multiple results, the system should return results ordered by confidence score with the highest confidence match first
**Validates: Requirements 2.5**

**Property 5: Gesture Storage Round-Trip**
*For any* gesture recorded in teaching mode, storing it in the vector database and then searching for it should return the same gesture with high confidence
**Validates: Requirements 4.4, 9.1**

**Property 6: Speech Recognition Error Recovery**
*For any* speech recognition error encountered, the system should automatically attempt to restart the speech service while preserving the last complete transcription
**Validates: Requirements 3.4, 3.5**

**Property 7: Profile Configuration Consistency**
*For any* user profile selection, the system should consistently apply the appropriate settings (visual priority for deaf users, hybrid mode for hard-of-hearing users) and persist the choice locally
**Validates: Requirements 6.2, 6.3, 6.4**

**Property 8: Sentence Building Accumulation**
*For any* sequence of high-confidence sign recognitions, the sentence builder should automatically accumulate them in order and provide speech synthesis options for the complete sentence
**Validates: Requirements 7.1, 7.2, 7.3**

**Property 9: Context-Aware Reply Generation**
*For any* transcribed speech containing recognized keywords, the system should generate relevant reply suggestions (up to 6) and convert selected suggestions to speech output
**Validates: Requirements 8.1, 8.2, 8.3, 8.4**

**Property 10: Emergency Response Consistency**
*For any* emergency button activation, the system should speak the associated phrase with enhanced volume and trigger appropriate visual feedback (screen flashing for panic mode)
**Validates: Requirements 5.2, 5.3**

**Property 11: Data Persistence Round-Trip**
*For any* learned gesture stored in the system, restarting the application should restore the gesture from backup files with identical recognition capability
**Validates: Requirements 9.2**

**Property 12: Permission Handling Graceful Degradation**
*For any* camera or microphone permission denial, the system should handle the error gracefully without crashing and provide appropriate user feedback
**Validates: Requirements 11.3, 11.4**

**Property 13: Interface Responsiveness**
*For any* screen size or device type, the system interface should adapt appropriately while maintaining all core functionality
**Validates: Requirements 11.2**

## Error Handling

### Gesture Recognition Errors
- **Hand Tracking Loss**: Zero-pad missing frames to maintain vector dimensions
- **Invalid Landmarks**: Sanitize NaN values to 0.0 coordinates
- **Camera Access Denied**: Display clear error message and disable gesture features
- **MediaPipe Model Loading Failure**: Show loading indicator and retry mechanism

### Vector Database Errors
- **Dimension Mismatch**: Reset collection and delete incompatible backups
- **Search Failures**: Log errors and return "Unknown" with 0.0 confidence
- **Storage Failures**: Display error message and maintain system stability
- **Backup Corruption**: Handle gracefully and start with empty database

### Speech Recognition Errors
- **API Unavailability**: Disable speech features with user notification
- **Permission Denied**: Graceful degradation with visual-only mode
- **Network Errors**: Auto-retry with exponential backoff
- **Language Support Issues**: Fallback to default language settings

### System Resource Errors
- **Memory Limitations**: Prioritize core recognition over visual effects
- **CPU Overload**: Reduce processing frequency while maintaining functionality
- **Storage Full**: Implement cleanup mechanisms for old gesture data
- **Browser Compatibility**: Provide clear error messages and feature detection

## Testing Strategy

### Dual Testing Approach

The Sign-Bridge system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific gesture recognition examples with known inputs/outputs
- Edge cases like missing camera permissions or corrupted data
- Integration points between frontend and backend components
- Emergency feature activation and visual feedback
- User profile configuration and persistence

**Property-Based Tests** focus on:
- Universal properties that hold across all gesture inputs
- Normalization invariance across different hand positions and scales
- Confidence threshold behavior across all similarity search results
- Data persistence round-trip properties for any learned gesture
- Error recovery behavior across all possible failure scenarios

### Property-Based Testing Configuration

**Testing Framework**: Use fast-check for JavaScript/TypeScript frontend testing and Hypothesis for Python backend testing

**Test Configuration**:
- Minimum 100 iterations per property test to ensure statistical confidence
- Each property test must reference its corresponding design document property
- Tag format: **Feature: sign-bridge, Property {number}: {property_text}**

**Generator Strategies**:
- **Gesture Vectors**: Generate valid 1890-dimensional arrays with realistic landmark coordinates
- **Confidence Scores**: Generate floating-point values between 0.0 and 1.0
- **User Profiles**: Generate valid profile configurations and settings
- **Speech Text**: Generate various text inputs with different keyword combinations
- **Error Conditions**: Generate various failure scenarios for robust error testing

**Example Property Test Structure**:
```typescript
// Feature: sign-bridge, Property 1: Gesture Vector Consistency
test('gesture vectors always have 1890 dimensions', () => {
  fc.assert(fc.property(
    gestureSequenceGenerator(), // Generates 30-frame sequences
    (gestureSequence) => {
      const vector = processGestureSequence(gestureSequence);
      return vector.length === 1890;
    }
  ), { numRuns: 100 });
});
```

### Integration Testing Strategy

**Frontend-Backend Integration**:
- Test complete gesture recognition pipeline from camera to speech output
- Verify API contract compliance between React frontend and FastAPI backend
- Test real-time performance under various network conditions

**Database Integration**:
- Test Qdrant vector operations with various gesture data sizes
- Verify backup and restore functionality across system restarts
- Test concurrent access patterns for multiple users

**Browser Compatibility Testing**:
- Test MediaPipe functionality across Chrome, Firefox, Safari, Edge
- Verify Web Speech API behavior across different browsers and languages
- Test responsive design across mobile and desktop devices

**Accessibility Testing**:
- Verify screen reader compatibility for emergency features
- Test keyboard navigation for users with motor impairments
- Validate color contrast and visual feedback for users with visual impairments