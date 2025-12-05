# Template Selector

**Not sure which template to use?** Answer these questions:

## Question 1: What are you building?

**A) Adding AI features to existing app**  
→ Use `ai-integration-project`

**B) Building complete feature (UI + API + DB)**  
→ Use `full-stack-feature`

**C) Moving infrastructure/hosting**  
→ Use `infrastructure-migration`

**D) Showcase/demo project for portfolio**  
→ Use `portfolio-project`

## Question 2: Does it involve AI?

**Yes** → Definitely use `ai-integration-project`  
**No** → Continue to Question 3

## Question 3: How many "layers" are involved?

**One layer** (just frontend OR just backend)  
→ Use `full-stack-feature` (still works, just skip irrelevant sections)

**Multiple layers** (frontend + backend + database)  
→ Use `full-stack-feature`

**No code** (infrastructure/DevOps only)  
→ Use `infrastructure-migration`

## Still Not Sure?

### Use This Decision Tree:

```
Does it involve LLM/AI APIs?
├─ Yes → ai-integration-project
└─ No
   ├─ Is it infrastructure/hosting work?
   │  └─ Yes → infrastructure-migration
   └─ No
      ├─ Is it primarily for portfolio/showcase?
      │  └─ Yes → portfolio-project
      └─ No → full-stack-feature
```

## Common Scenarios

| Scenario | Template | Why |
|----------|----------|-----|
| Adding chatbot to website | AI Integration | AI feature |
| User authentication system | Full-Stack Feature | Complete feature |
| Migrating to Azure | Infrastructure Migration | Infra work |
| Architecture comparison demo | Portfolio Project | Showcase |
| Generic CRUD API | Full-Stack Feature | Complete app |
| Smart data extraction | AI Integration | AI feature |
| Payment processing | Full-Stack Feature | Complete feature |
| DNS/SSL setup | Infrastructure Migration | Infra work |
| CI/CD pipeline | Infrastructure Migration | DevOps work |

## When in Doubt

**Start with `full-stack-feature`** - it's the most general-purpose template and works for most projects.

You can always switch templates if you realize another one fits better.
