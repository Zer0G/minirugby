# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
A mobile web application to monitor live scores for a child rugby tournament, featuring:
- Administration panel for managing hierarchical tournament data (categories, pools, matches, match details)
- Real-time score updates during matches
- Role-based access (admin/coach vs. non-admin users)
- Simple configuration for icons, team names, and field organization
- Low-learning-curve technology stack suitable for non-professional developers

## Technology Stack
### Frontend
- **Framework**: React Native (cross-platform mobile app)
  - **Why**: Rapid development with reusable components, strong community support, and easy integration with third-party libraries
  - **Key Libraries**:
    - `react-native-firebase` (Authentication, Realtime Database)
    - `react-navigation` (Screen navigation)
    - `react-native-vector-icons` (Team icons)
    - `react-query` (Real-time data fetching)

### Backend
- **Framework**: Custom VPS-based backend (hosted on a virtual private server)
  - **Why**: Full control over infrastructure, scalable for growth, and cost-effective for non-enterprise use
  - **Tech Stack**: Node.js (HTTP server), Express (API framework), MongoDB (database), Nginx (reverse proxy)
  - **Security**: Basic role-based access control implemented in API endpoints

## Architecture
### Data Model
| Entity    | Key Fields |
|-----------|------------|
| Category  | ID, Name (e.g., "Under 8", "U8"), Order |
| Pool      | ID, Name, Category ID |
| Match     | ID, Pool ID, Name, Time, Field | ID, IsActive |
| MatchDetail | Match ID, Team1 ID, Team2 ID, Team1 Score, Team2 Score, Timestamp |
| Team      | ID, Name, Icon (Storage ref), Category ID |
| Field     | ID, Name, Location, Capacity |

### Key Features
1. **Admin Panel**:
   - Create/update/delete categories (e.g., "Under 8", "U8")
   - Manage pools within categories
   - Schedule matches per pool (time and field assignment)
   - Configure match details (teams, scores) replicated per category

2. **Live Score Updates**:
   - Admin interface for score increments
   - Real-time Sync across all admin dashboards
   - Timestamped historical records

3. **User Access Control**:
   - Admin/Coach: Edit scores, manage schedules
   - View-only for other users

4. **Dynamic Configuration**:
   - Editable age group categories and pool names
   - Custom validation rules for inputs

## Implementation Plan
| Phase | Duration | Key Activities |
|-------|----------|----------------|
| **1. Initial Setup** | 2 weeks | VPS infrastructure provisioning, React Native template, database setup |
| **2. Admin Panel** | 4 weeks | Category/pool/match management, team assignment, live scoreboard |
| **3. Security & Testing** | 1 week | Role-based API rules, score propagation tests |
| **4. Deployment** | 1 week | Build APK bundles, deploy backend to VPS, configure reverse proxy |

## Task Management
This project uses the TaskCreate and TaskUpdate tools to track progress:
- Break down each phase into specific tasks using TaskCreate
- When starting work on a task, update its status to 'in_progress' with TaskUpdate
- Mark tasks as 'completed' when finished
- Regularly review and clean up stale tasks (remove irrelevant or duplicated items)
- Use TaskList to view pending work and TaskGet for detailed task information

## Notes for Discussion
- **Security**: Basic role-based API authentication on VPS; no enterprise encryption needed
- **Team Icons**: Firebase Storage constraints (5MB max, PNG/JPEG only)
- **Offline Support**: Excluded for simplicity (requires internet)
- **Validation**: Custom rules for age groups, pools, and scores
- **Deployment**: Full backend stack deployed to VPS (Node.js/Express/MongoDB)

## Typical Commands Summary
| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies |
| `npm run build` | Compile application |
| `npm run lint` | Enforce code style |
| `npm test` | Run all tests |
| `npm test -- <test-name>` | Run specific test |
| `npm run format` | Apply Prettier formatting |
| `npm run docs` | Generate API documentation |
| `npm run deploy-vps` | Deploy backend to VPS (additional command to add) |
