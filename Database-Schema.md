# Database Schema (ERD)

## Entity Relationship Diagram

![ERD](https://github.com/user-attachments/assets/a878e9be-ebb0-448f-95cd-41a44a8e0b97)

---

## Tables Overview

| Table | Description |
|-------|-------------|
| `users` | System users (admin, moderator, citizen) |
| `checkpoints` | Checkpoint registry with status tracking |
| `checkpoint_status_history` | Log of checkpoint status changes |
| `incidents` | Road incidents and hazards |
| `reports` | Crowdsourced citizen reports |
| `report_votes` | Community voting on reports |
| `report_status_history` | Log of report status changes |
| `comments` | Comments on reports |
| `subscriptions` | User alert subscriptions |
| `alerts` | Generated alert notifications |
| `refresh_tokens` | JWT refresh tokens |