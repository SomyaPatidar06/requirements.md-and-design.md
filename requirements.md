# Requirements Document

## Introduction

Sign-Bridge is an AI-powered, bidirectional communication tool designed to bridge the communication gap for Deaf and Hard-of-Hearing individuals. The system provides real-time translation between sign language gestures and spoken audio, plus voice-to-text transcription capabilities. It enables seamless communication between sign language users and hearing individuals through advanced computer vision and speech recognition technologies.

## Glossary

- **Sign_Bridge_System**: The complete AI-powered communication application including frontend, backend, and database components
- **Hand_Gesture_Recognizer**: The MediaPipe-based component that captures and processes hand landmarks from video input
- **Vector_Database**: The Qdrant database that stores normalized hand gesture sequences as high-dimensional vectors
- **Translation_Engine**: The component that converts sign language gestures to text and speech using similarity search
- **Voice_Bridge**: The Web Speech API component that provides real-time speech-to-text transcription
- **Teaching_Mode**: The system mode that allows users to record and store new sign language gestures
- **Emergency_Sidebar**: The quick-access panel providing emergency phrases and panic mode functionality
- **User_Profile**: The configuration setting that customizes the interface for "Deaf from Birth" or "Hard of Hearing" users
- **Sentence_Builder**: The component that accumulates recognized signs into complete sentences
- **Smart_Context_Replies**: The system that generates contextual quick responses based on detected speech
- **Landmark_Coordinates**: The 21 3D coordinate points representing hand joint positions captured by MediaPipe
- **Gesture_Sequence**: A 30-frame sequence of hand landmarks representing a complete sign language gesture
- **Confidence_Threshold**: The minimum similarity score required for gesture recognition (typically 0.65-0.85)
- **Normalization_Process**: The algorithm that makes gestures scale and position invariant by centering on wrist coordinates
- **Cosine_Similarity**: The mathematical measure used to compare gesture vectors in the database

## Requirements

### Requirement 1: Hand Gesture Recognition and Processing

**User Story:** As a sign language user, I want the system to accurately capture and recognize my hand gestures, so that I can communicate effectively through sign language.

#### Acceptance Criteria

1. WHEN a user places their hand in the camera view, THE Hand_Gesture_Recognizer SHALL detect and track 21 hand landmarks in real-time
2. WHEN hand landmarks are detected, THE System SHALL normalize the coordinates to be scale and position invariant
3. WHEN processing gesture sequences, THE System SHALL capture 30 consecutive frames at 20 FPS to form complete gesture patterns
4. WHEN landmarks are captured, THE System SHALL convert them into 1890-dimensional vectors (30 frames × 21 landmarks × 3 coordinates)
5. WHEN hand tracking is lost, THE System SHALL handle missing frames by zero-padding the landmark data

### Requirement 2: Real-time Sign Language Translation

**User Story:** As a sign language user, I want my gestures to be translated into text and speech in real-time, so that hearing individuals can understand my communication.

#### Acceptance Criteria

1. WHEN a complete gesture sequence is captured, THE Translation_Engine SHALL search the Vector_Database using cosine similarity
2. WHEN similarity search returns results, THE System SHALL only accept matches with confidence above 0.65
3. WHEN a high-confidence match is found (>0.85), THE System SHALL automatically convert the recognized sign to speech
4. WHEN translation occurs, THE System SHALL display the recognized sign with confidence percentage
5. WHEN multiple similar gestures exist, THE System SHALL return the highest confidence match

### Requirement 3: Voice-to-Text Transcription

**User Story:** As a Deaf or Hard-of-Hearing user, I want to see real-time captions of spoken words, so that I can understand what hearing individuals are saying.

#### Acceptance Criteria

1. WHEN the Voice_Bridge is activated, THE System SHALL use Web Speech API to capture audio input
2. WHEN speech is detected, THE System SHALL transcribe it to text in real-time with interim results
3. WHEN transcription is active, THE System SHALL support Indian English (en-IN) for optimal Hinglish recognition
4. WHEN speech recognition encounters errors, THE System SHALL automatically restart the service
5. WHEN speech input stops, THE System SHALL maintain the last complete transcription

### Requirement 4: Teaching Mode for Custom Gestures

**User Story:** As a sign language user, I want to teach the system new gestures, so that I can expand the vocabulary and personalize my communication.

#### Acceptance Criteria

1. WHEN a user enters Teaching_Mode, THE System SHALL provide an interface to input gesture labels
2. WHEN recording a new gesture, THE System SHALL capture exactly 30 frames over 1.5 seconds
3. WHEN recording is active, THE System SHALL display real-time progress feedback
4. WHEN a gesture is recorded, THE System SHALL normalize and store it in the Vector_Database
5. WHEN storage is complete, THE System SHALL confirm successful learning of the new gesture

### Requirement 5: Emergency Communication Features

**User Story:** As a Deaf or Hard-of-Hearing user, I want quick access to emergency phrases, so that I can communicate urgent needs effectively.

#### Acceptance Criteria

1. WHEN the Emergency_Sidebar is accessed, THE System SHALL provide immediate access to critical phrases
2. WHEN an emergency button is pressed, THE System SHALL speak the phrase loudly with enhanced volume
3. WHEN panic mode is triggered, THE System SHALL flash the screen to attract visual attention
4. WHEN emergency phrases are used, THE System SHALL include "HELP ME", "POLICE", "DOCTOR", and "I AM DEAF" options
5. WHEN emergency mode is active, THE System SHALL prioritize audio output over other system sounds

### Requirement 6: User Profile Customization

**User Story:** As a user with specific hearing needs, I want the system to adapt to my communication preferences, so that I get an optimized experience.

#### Acceptance Criteria

1. WHEN a new user starts the system, THE System SHALL present profile selection between "Deaf from Birth" and "Hard of Hearing"
2. WHEN "Deaf from Birth" profile is selected, THE System SHALL prioritize visual feedback and auto-start sign translation
3. WHEN "Hard of Hearing" profile is selected, THE System SHALL enable hybrid audio/visual mode with speech captions
4. WHEN a profile is chosen, THE System SHALL store the preference locally for future sessions
5. WHEN users want to change profiles, THE System SHALL allow profile switching through the interface

### Requirement 7: Sentence Building and Context Management

**User Story:** As a sign language user, I want to build complete sentences from individual signs, so that I can express complex thoughts and ideas.

#### Acceptance Criteria

1. WHEN signs are recognized with high confidence, THE Sentence_Builder SHALL automatically add them to the current sentence
2. WHEN building sentences, THE System SHALL display accumulated words in a dedicated sentence bar
3. WHEN a sentence is complete, THE System SHALL provide options to speak the entire sentence
4. WHEN users want to modify sentences, THE System SHALL allow clearing and manual word addition
5. WHEN context is relevant, THE System SHALL suggest related words based on the current sign

### Requirement 8: Smart Context-Aware Replies

**User Story:** As a user receiving speech input, I want contextually relevant reply suggestions, so that I can respond quickly and appropriately.

#### Acceptance Criteria

1. WHEN speech is transcribed, THE Smart_Context_Replies SHALL analyze the content for keywords
2. WHEN relevant keywords are detected, THE System SHALL suggest appropriate response phrases
3. WHEN multiple context matches exist, THE System SHALL display up to 6 relevant suggestions
4. WHEN reply suggestions are selected, THE System SHALL convert them to speech output
5. WHEN no context matches are found, THE System SHALL not display irrelevant suggestions

### Requirement 9: Data Management and Persistence

**User Story:** As a system administrator, I want gesture data to be properly managed and persisted, so that the system maintains learned vocabulary across sessions.

#### Acceptance Criteria

1. WHEN new gestures are learned, THE Vector_Database SHALL persist them to local storage immediately
2. WHEN the system starts, THE System SHALL restore previously learned gestures from backup files
3. WHEN users want to manage vocabulary, THE System SHALL provide interfaces to view and delete learned signs
4. WHEN data corruption occurs, THE System SHALL handle errors gracefully and maintain system stability
5. WHEN users request data reset, THE System SHALL clear all learned gestures after confirmation

### Requirement 10: Performance and Real-time Processing

**User Story:** As a user requiring real-time communication, I want the system to process gestures and speech with minimal latency, so that conversations flow naturally.

#### Acceptance Criteria

1. WHEN processing video input, THE Hand_Gesture_Recognizer SHALL maintain 20 FPS processing rate
2. WHEN performing similarity search, THE Vector_Database SHALL return results within 100ms
3. WHEN converting text to speech, THE System SHALL initiate audio output within 200ms
4. WHEN handling multiple concurrent operations, THE System SHALL maintain responsive user interface
5. WHEN system resources are limited, THE System SHALL prioritize core recognition functions over visual effects

### Requirement 11: Cross-Platform Compatibility and Accessibility

**User Story:** As a user with diverse technology needs, I want the system to work across different devices and browsers, so that I can access communication tools anywhere.

#### Acceptance Criteria

1. WHEN accessing the system, THE Frontend SHALL work on modern web browsers with camera and microphone support
2. WHEN using different devices, THE System SHALL adapt the interface for various screen sizes
3. WHEN camera permissions are required, THE System SHALL request and handle user consent appropriately
4. WHEN microphone access is needed, THE System SHALL gracefully handle permission denials
5. WHEN browser compatibility issues arise, THE System SHALL provide clear error messages and fallback options