# CodeBuddy - AI Learning & Coding Companion for Students

CodeBuddy is an AI-powered learning platform that helps students learn programming faster through personalized, interactive guidance. The platform focuses on understanding over memorization by providing step-by-step explanations, intelligent debugging assistance, adaptive practice problems, and personalized learning paths.

## Problem Statement

Students often struggle to learn programming because:
- Errors are hard to debug and explanations are confusing
- They don't know what to learn next or how to practice effectively
- They copy code without understanding, leading to weak fundamentals

## Solution

CodeBuddy works like a "mentor in your IDE" that teaches while you code by:
- Explaining code step-by-step in simple language
- Helping debug errors with reasons and fixes
- Generating practice problems and mini-projects based on student level
- Tracking progress and building personalized learning paths

## Core Features

1. **Explain My Code**: Line-by-line explanation + summary + key concepts used
2. **Error Solver**: Paste error → reason → fix → "what to learn" suggestion
3. **Hint Mode**: Progressive hints without direct answers (like a real tutor)
4. **Practice Generator**: Generates problems by difficulty (easy/medium/hard)
5. **Mini-Project Builder**: Suggests projects with stepwise milestones
6. **Progress Tracker**: Skill map + weak-area detection
7. **Quiz & Flashcards**: Quick revision based on last session
8. **Resource Recommender**: Suggests best next video/article based on current confusion

## Technology Stack

### Frontend
- React 18 with TypeScript
- Vite for build tooling
- Tailwind CSS for styling
- Prism.js for syntax highlighting

### Backend
- Python 3.11+ with FastAPI
- LangChain for LLM orchestration
- OpenAI GPT-4 for AI capabilities

### Infrastructure (AWS)
- Lambda for serverless compute
- API Gateway for HTTP routing
- DynamoDB for NoSQL storage
- S3 for object storage
- Pinecone for vector search
- CloudWatch for monitoring

## Project Structure

```
.kiro/specs/codebuddy-ai-learning-platform/
├── requirements.md  # Detailed requirements with acceptance criteria
├── design.md        # System architecture and technical design
└── tasks.md         # Implementation plan with tasks
```

## Getting Started

1. Review the requirements document: `.kiro/specs/codebuddy-ai-learning-platform/requirements.md`
2. Study the design document: `.kiro/specs/codebuddy-ai-learning-platform/design.md`
3. Follow the implementation plan: `.kiro/specs/codebuddy-ai-learning-platform/tasks.md`

## USP (Unique Selling Proposition)

**"CodeBuddy converts every doubt, error, and code snippet into a personalized micro-lesson + practice plan."**

## Roadmap

**Phase 1 (MVP)**: Explain code + Debug errors + Basic practice generator  
**Phase 2**: Personalized learning path + Skill map + Mini-project builder  
**Phase 3**: IDE extension + Peer sharing + Community challenges

## License

MIT License

---

**CodeBuddy — Learn by coding. Understand by doing.**
