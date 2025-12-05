# Architecture Documentation

## System Overview

[High-level description of how the pieces fit together]

### Architecture Diagram

```mermaid
graph TB
    A[User Interface] -->|User Input| B[Frontend App]
    B -->|API Request| C[Backend API]
    C -->|Prompt| D[AI Service]
    D -->|Response| C
    C -->|Data| E[Database]
    
    style D fill:#f9f,stroke:#333,stroke-width:2px
```

[Note: Replace with your actual architecture. Use Mermaid, draw.io, or whatever works]

## Component Design

### Frontend Integration
**Location:** [Where in the codebase]
**Responsibilities:** 
- Capture user input
- Display AI-suggested results
- Handle loading/error states

**Key Files:**
- `component1.tsx` - [Purpose]
- `service.ts` - [Purpose]

### Backend API Layer
**Endpoint:** `POST /api/ai/extract-contact`
**Responsibilities:**
- Validate input
- Call AI service
- Transform response
- Handle errors

**Key Files:**
- `AIController.cs` - [Purpose]
- `AIService.cs` - [Purpose]

### AI Service Integration
**Provider:** [Azure OpenAI / Claude API / etc.]
**Model:** [Which model/version]
**Configuration:**
```
Temperature: 0.3 (deterministic for data extraction)
Max Tokens: 500
Timeout: 10 seconds
```

**Prompt Engineering:**
[Include your actual prompt template or link to it]

## Key Design Decisions

### Decision 1: [Modal vs Inline AI Features]
**Chosen:** Modal popup
**Alternatives Considered:** 
- Inline suggestions
- Side panel

**Rationale:** 
- Better UX for reviewing AI suggestions before accepting
- Easier to implement
- Clearer user intent (explicitly invoking AI)

**Trade-offs:**
- Extra click required
- Interrupts flow slightly

### Decision 2: [API Choice - Why Claude vs OpenAI]
**Chosen:** Claude API
**Alternatives Considered:**
- Azure OpenAI
- Local model

**Rationale:**
- Better at structured data extraction
- Clearer pricing
- Faster response times in testing

**Trade-offs:**
- Another vendor dependency
- Less enterprise support vs Azure

## Data Flow

### Smart Data Extraction Flow
```
1. User clicks "Paste Contact Info" button
2. Modal opens with textarea
3. User pastes unstructured text
4. Frontend sends to /api/ai/extract
5. Backend constructs prompt with schema
6. AI returns structured JSON
7. Backend validates response
8. Frontend pre-fills form fields
9. User reviews and saves
```

## Error Handling

### AI Service Failures
- **Timeout:** Retry once, then show error
- **Invalid Response:** Log and show "Unable to parse" message
- **Rate Limit:** Queue request, retry after delay
- **Cost Limit:** Disable feature, notify admin

### Fallback Strategy
[What happens when AI is unavailable?]
- Feature gracefully degrades
- Manual entry still works
- No data loss

## Security Considerations

- **API Keys:** Stored in environment variables, never in code
- **User Input:** Sanitized before sending to AI
- **AI Output:** Validated against schema before use
- **Rate Limiting:** Max 10 AI requests per user per minute
- **Cost Controls:** Daily budget limit of $X

## Performance Considerations

- **Response Time:** Target < 2 seconds for AI extraction
- **Caching:** Cache common patterns (TBD if needed)
- **Batch Processing:** Not applicable (real-time feature)

## Cost Analysis

### Per-Request Cost
- **AI API:** $0.002 per request (average)
- **Compute:** Negligible (serverless)
- **Storage:** Minimal

### Monthly Estimates
- **Expected Volume:** 1,000 extractions/month
- **Estimated Cost:** ~$2/month
- **ROI:** Time savings >> cost

## Testing Strategy

### Unit Tests
- AI service wrapper (mocked responses)
- Response validation logic
- Error handling paths

### Integration Tests
- End-to-end extraction flow
- Edge cases (malformed input)

### Manual Testing
- Real-world contact info examples
- Various formats and edge cases

## Deployment Notes

### Environment Variables Required
```
AI_API_KEY=xxx
AI_API_ENDPOINT=xxx
AI_MODEL_VERSION=xxx
AI_MAX_TOKENS=500
```

### Feature Flags
- `ENABLE_AI_FEATURES=true` - Master switch

## Future Enhancements

### Phase 2 Ideas
- [ ] Support for batch extraction
- [ ] Learning from corrections (feedback loop)
- [ ] Multiple AI providers with failover
- [ ] Cost optimization through prompt caching

## References
- [AI API Documentation](https://...)
- [Prompt Engineering Guide](https://...)
- [Cost Calculator](https://...)
