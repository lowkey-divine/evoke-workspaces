# API Contracts

Base URL: `/api/v1/`
Authentication: JWT (RS256 in production)
Rate limiting: Fail-closed on all endpoints

---

## Route Groups

### Authentication (`authRoutes`)
| Method | Path | Purpose |
|--------|------|---------|
| POST | `/auth/register` | Create account |
| POST | `/auth/login` | Authenticate (rate-limited) |
| POST | `/auth/refresh` | Refresh JWT token (rate-limited) |
| POST | `/auth/password-reset` | Request password reset (rate-limited) |
| POST | `/auth/logout` | End session |

### Families (`familyRoutes`)
| Method | Path | Purpose |
|--------|------|---------|
| POST | `/families` | Create family |
| GET | `/families/:id` | Get family details |
| PUT | `/families/:id` | Update family |
| DELETE | `/families/:id` | Delete family |

### Family Invites (`familyInviteRoutes`)
| Method | Path | Purpose |
|--------|------|---------|
| POST | `/families/:id/invites` | Generate invite code (rate-limited) |
| POST | `/families/join` | Join via invite code |

### Capabilities (`capabilityRoutes`)
| Method | Path | Purpose |
|--------|------|---------|
| GET | `/profiles/:id/capabilities` | Get capability matrix |
| PUT | `/profiles/:id/capabilities` | Update capabilities |

### Heritage (`heritageRoutes`)
| Method | Path | Purpose |
|--------|------|---------|
| POST | `/families/:id/heritage` | Create heritage recipe |
| GET | `/families/:id/heritage` | List heritage recipes |
| PUT | `/heritage/:id` | Update heritage recipe |

### AI Integration (`aiRoutes`)
| Method | Path | Purpose |
|--------|------|---------|
| POST | `/ai/suggest-recipes` | Get recipe suggestions |
| POST | `/ai/meal-plan` | Generate meal plan |
| POST | `/ai/dietary-analysis` | Analyze dietary needs |

### Health & Nutrition (`familyHealthRoutes`)
| Method | Path | Purpose |
|--------|------|---------|
| GET | `/families/:id/health` | Get family health data (encrypted) |
| PUT | `/profiles/:id/health` | Update health data |

### Additional Routes
- `activityRoutes` — User activity
- `adminRoutes` — Administrative operations
- `ageVerificationRoutes` — COPPA age verification (28 VPC-protected routes)
- `budgetRoutes` — Food budget tracking
- `batchCookingRoutes` — Batch cooking sessions
- `dashboardRoutes` — Family dashboard
- `diningGroupRoutes` — Dining group management
- `familyCoordinationRoutes` — Cooking coordination
- `familyJournal` — Recipe journal entries
- `cookingNotesRoutes` — Session notes
- `culturalSettingsRoutes` — Heritage settings
- Data portability and departure (account deletion) routes

---

## Security Patterns

All routes follow these patterns:
- **IDOR protection:** Family isolation verified — users can only access their own family's data
- **Rate limiting:** 7 fail-closed limiters (deny on Redis error)
- **JWT validation:** RS256 required in production, no silent HS256 fallback
- **Token binding:** Unique jti in all tokens, max 10 concurrent sessions
- **VPC gating:** 28 routes require Verifiable Parental Consent for under-13 access

---

## Error Response Format

```json
{
  "error": "Human-readable error message",
  "code": "MACHINE_READABLE_CODE"
}
```

Error payloads never contain personal data. Sentry captures errors with route and status code only.
