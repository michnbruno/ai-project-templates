# Getting Started with AI Project Templates

## Quick Start (5 minutes)

### 1. Choose Your Template

**Have an existing project?** Pick the template that best matches:
- **AI Integration Project** → Adding AI features to existing app
- **Full-Stack Feature** → Building complete features (frontend + backend + database)
- **Infrastructure Migration** → Cloud migrations, hosting changes, DevOps
- **Portfolio Project** → Showcase/demo projects for portfolio

**New project?** Start with **Full-Stack Feature** template.

### 2. Copy Template to Your Project

```bash
# Option A: Copy into your existing repository
cp -r templates/ai-integration-project/* /path/to/your/project/docs/

# Option B: Create new repository with template
mkdir my-new-project
cp -r templates/full-stack-feature/* my-new-project/
cd my-new-project
git init
```

### 3. Fill In PROJECT.md (Start Here)

Open `PROJECT.md` and fill in:
- Overview (1 paragraph - what & why)
- Technical Scope (what you're building)
- Tech Stack (technologies you're using)
- Timeline (start date, target completion)

**That's it to start!** This gives you structure immediately.

### 4. Use as You Work

**ARCHITECTURE.md** - Fill in as you make design decisions  
**TRACKING.md** - Update milestones and tasks as you go  
**COLLABORATION-LOG.md** - Document AI collaboration patterns (if using AI)

## Which Template Should I Use?

### ✅ Use "AI Integration Project" When:
- Adding AI capabilities to existing application
- Integrating LLM APIs (Claude, OpenAI, etc.)
- Building smart features (extraction, validation, suggestions)
- **Example:** Adding AI-powered data entry to CRUD app

### ✅ Use "Full-Stack Feature" When:
- Building complete feature from UI to database
- Authentication, user management, data processing
- Anything with frontend + backend + database components
- **Example:** User authentication system, reporting feature

### ✅ Use "Infrastructure Migration" When:
- Moving hosting platforms
- Cloud migrations (on-prem to Azure/AWS)
- CI/CD pipeline setup
- DNS, SSL, deployment automation
- **Example:** Migrating from shared hosting to Azure

### ✅ Use "Portfolio Project" When:
- Building showcase/demo projects
- Projects primarily for resume/portfolio value
- Architectural demonstrations
- **Example:** Framework comparison, architecture showcase

## Typical Workflow

### Day 1: Project Setup
1. Copy template to your project
2. Fill in PROJECT.md overview and scope
3. Commit to git
4. **Time:** 15 minutes

### Week 1: Active Development
1. Update TRACKING.md with milestones
2. Add tasks as you think of them
3. Document key decisions in ARCHITECTURE.md
4. Log AI collaboration patterns if applicable
5. **Time:** 5-10 minutes per day

### Weekly Review
1. Update progress percentages in TRACKING.md
2. Review what worked/didn't in COLLABORATION-LOG.md
3. Adjust estimates and timelines
4. **Time:** 30 minutes

### Project Completion
1. Fill in "Portfolio Value" section in PROJECT.md
2. Write resume bullet points (ready to paste)
3. Document interview talking points
4. Complete retrospective
5. **Time:** 1 hour (very valuable hour!)

## Tips for Success

### Keep It Lightweight
- **Don't overthink it** - these are guidelines, not requirements
- **Fill in as you go** - don't write everything upfront
- **Skip sections that don't apply** - not every project needs everything

### Focus on Value
- **Portfolio Value section is gold** - write your resume bullets as you complete milestones
- **Interview Talking Points** - document stories as they happen, not months later
- **Architecture Decisions** - capture the "why" while you remember it

### Make It a Habit
- **Update after significant work** - not every commit, but after big accomplishments
- **Review weekly** - 30 minutes to keep everything current
- **Reference during interviews** - these docs become your prep material

## Common Questions

### Q: Do I need all four files for every project?
**A:** No. Start with PROJECT.md. Add others as needed.

### Q: Should I commit these to my main repository?
**A:** Yes, typically in a `/docs` folder. Or create a separate docs repository.

### Q: What if my project doesn't fit a template?
**A:** Use the closest template and modify. These are starting points, not rigid structures.

### Q: How detailed should I make these?
**A:** Enough detail that "future you" understands the project 6 months later. Usually 2-3 paragraphs per section.

### Q: Do I update these after project completion?
**A:** Yes! Add retrospective notes, final metrics, lessons learned. That's when portfolio value becomes clearest.

## Example: Your First 30 Minutes

Let's say you're starting an AI integration project:

**Minute 0-5:** Copy ai-integration-project template  
**Minute 5-10:** Fill in PROJECT.md overview and tech stack  
**Minute 10-15:** List 3-5 features in "What's In Scope"  
**Minute 15-20:** Write 1 paragraph about business value  
**Minute 20-25:** Set timeline (start date, rough target)  
**Minute 25-30:** Create first 2-3 milestones in TRACKING.md

**Done!** You now have structure that will save you hours later.

## Next Steps

1. Pick a current or upcoming project
2. Choose appropriate template
3. Spend 30 minutes filling in PROJECT.md
4. Start using TRACKING.md as you work
5. Come back here if you need guidance

## Need Help?

See `/examples` directory for completed project examples:
- `website-consolidation` - Infrastructure migration example
- `generic-crud-ai` - AI integration example (coming soon)

---

**Remember:** Perfect is the enemy of done. Start simple, iterate as needed, focus on capturing value for your future self.
