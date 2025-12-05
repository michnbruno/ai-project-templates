# Website Infrastructure Consolidation

## Overview
Migrated six websites from expensive Winhost shared hosting ($25.99/month) to Azure Static Web Apps ($0/month for standard tier), achieving $304 annual cost savings while maintaining all functionality and improving deployment automation.

## Business Value
- **Primary Goal:** Reduce hosting costs without sacrificing functionality or reliability
- **Target Users:** Self (portfolio sites) and entertainment business clients
- **Success Metrics:** 
  - ✅ $304/year cost savings
  - ✅ All sites operational with SSL
  - ✅ GitHub Actions CI/CD pipeline
  - ✅ Zero downtime migration

## Technical Scope

### What's In Scope
- [x] Migrate 6 domains to Azure Static Web Apps
- [x] Configure custom domains and SSL certificates
- [x] Set up GitHub Actions deployment pipeline
- [x] DNS configuration and verification
- [x] Subdomain routing

### What's Out of Scope
- ❌ Backend API migration (static sites only)
- ❌ Database-driven sites (future consideration)
- ❌ Complex routing requirements

## Tech Stack
- **Frontend:** Static HTML/CSS/JavaScript
- **Hosting:** Azure Static Web Apps (Free tier)
- **CI/CD:** GitHub Actions
- **DNS:** Azure DNS / Domain registrar DNS
- **Version Control:** GitHub

## Sites Migrated

| Site | Domain | Status | Notes |
|------|--------|--------|-------|
| Main Portfolio | michb.net | ✅ Complete | Primary domain |
| Magic Portfolio | mostly-magic.net | ✅ Complete | SSL verified |
| Projects Showcase | mbruno-projects.com | ✅ Complete | Recent migration |
| Juggling Site | juggling.mostly-magic.net | ✅ Complete | Subdomain routing |
| Additional Sites | (2 more) | ✅ Complete | All operational |

## Portfolio Value

### Resume Bullet Points
- "Led infrastructure consolidation project reducing annual hosting costs by $304 (100%) through strategic Azure Static Web Apps migration"
- "Architected and implemented automated CI/CD pipeline using GitHub Actions for 6 production websites"
- "Managed DNS migration and SSL certificate configuration across multiple domains with zero downtime"
- "Consolidated 6 websites from legacy shared hosting to modern Azure PaaS with improved deployment automation"

### Interview Talking Points

**Technical Challenge: DNS and SSL Certificate Issues**
During migration, encountered complex certificate validation issues where Azure couldn't verify domain ownership due to DNS propagation delays and CNAME flattening at apex domains. Systematically debugged using Azure portal diagnostics, nslookup, and SSL checker tools. Solution involved proper TXT record configuration and understanding of DNS TTL implications.

**Architecture Decision: Why Azure Static Web Apps**
Evaluated three approaches:
1. Keep Winhost ($304/year, legacy platform)
2. Azure App Service ($13+/month, overkill for static sites)
3. Azure Static Web Apps ($0/month, purpose-built)

Chose Static Web Apps because:
- Perfect fit for static HTML sites
- Free tier includes custom domains and SSL
- Built-in GitHub Actions integration
- Global CDN included
- Minimal operational overhead

Trade-off: Limited to static content, but that's all these sites need.

**Learning/Growth: Infrastructure as Code Thinking**
This project reinforced the value of automation and modern DevOps practices. Moving from manual FTP uploads to GitHub Actions deployments improved my workflow and made updates trivial. Also deepened understanding of DNS, SSL certificates, and Azure PaaS offerings.

## Timeline
- **Started:** Early November 2024
- **Completed:** December 2024
- **Status:** Complete, all sites operational

## Challenges Solved

### Challenge 1: SSL Certificate Validation
**Problem:** Azure couldn't validate domain ownership for SSL certificate issuance  
**Root Cause:** DNS records not properly configured, CNAME flattening issues at apex  
**Solution:** Added TXT validation records, used asuid.* subdomains for verification  
**Time to Resolve:** ~3 hours of debugging across multiple domains

### Challenge 2: Subdomain Routing
**Problem:** juggling.mostly-magic.net subdomain needed to point to separate Static Web App  
**Root Cause:** Initial misconfiguration of CNAME records  
**Solution:** Proper CNAME setup pointing to azurestaticapps.net endpoint  
**Time to Resolve:** 30 minutes

### Challenge 3: DNS Propagation Delays
**Problem:** DNS changes took hours to propagate, slowing verification  
**Learning:** Check with nslookup and online DNS checkers before assuming Azure portal is wrong  
**Solution:** Patience + systematic verification using multiple tools

## Cost Analysis

### Before Migration
- **Winhost Shared Hosting:** $25.99/month = $311.88/year
- **Features:** FTP access, outdated control panel, no automation

### After Migration  
- **Azure Static Web Apps:** $0/month (free tier)
- **Additional Features:** 
  - Global CDN
  - Automatic SSL
  - GitHub Actions CI/CD
  - Staging environments
  - Better performance

### Savings
- **Annual Savings:** $304+
- **ROI:** Migration effort ~12 hours, payback immediate
- **Qualitative Benefits:** Modern workflow, better DX, easier updates

## Technical Learnings

### DNS & SSL
- Apex domain vs subdomain CNAME differences
- TXT record validation for domain ownership
- DNS propagation timelines (hours, not minutes)
- SSL certificate validation processes

### Azure Static Web Apps
- Configuration via staticwebapp.config.json
- Custom domain setup workflow
- GitHub Actions integration
- Deployment slots for staging

### GitHub Actions
- Automated deployment on push to main
- Secrets management for Azure credentials
- Build and deploy workflow structure

## Links
- **GitHub Repositories:** Multiple repos, one per site
- **Live Sites:** 
  - https://michb.net
  - https://mostly-magic.net  
  - https://mbruno-projects.com
  - (others)
- **Documentation:** Internal notes on DNS configuration patterns

## Related Projects
- Portfolio Projects Dashboard (manages this and other portfolio work)
- Event-Driven Architecture Demo (another Azure Static Web App deployment)
- Generic CRUD Application (potential future migration to Static Web App frontend)

---

## Retrospective

**What Went Well:**
- Cost savings exceeded expectations (100% reduction)
- Zero downtime migrations
- All sites operational with improved performance
- Learned valuable Azure DNS/SSL patterns

**What Could Be Better:**
- DNS propagation delays were frustrating (unavoidable)
- SSL validation errors were opaque (improved debugging skills)
- Documentation of the process could have been more systematic initially

**Future Improvements:**
- Document DNS configuration patterns for faster future migrations
- Create template/checklist for Static Web App setup
- Consider Azure Front Door for more advanced routing needs (if required)
