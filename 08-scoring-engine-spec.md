# 08. Scoring Engine Specification

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. Matching Algorithm Overview

The scoring engine matches candidates to jobs and jobs to candidates using a multi-factor algorithm based on:
1. **Skill Compatibility** (40%)
2. **Experience Level** (30%)
3. **Location Proximity** (20%)
4. **Culture Fit** (10%)

---

## 2. Skill Compatibility Scoring (40%)

### 2.1 Algorithm

```python
def calculate_skill_score(job_requirements, candidate_skills, evaluations):
    """
    Score: 0-100
    - Exact matches: Full points
    - Related skills: Partial points
    - Missing skills: 0 points
    """
    
    total_required = len(job_requirements)
    total_matched = 0
    total_match_percentage = 0
    
    for required_skill in job_requirements:
        # Check exact match
        exact_match = find_exact_skill(required_skill, candidate_skills)
        if exact_match:
            skill_level = get_proficiency_level(exact_match)
            proficiency_score = {
                'beginner': 0.4,
                'intermediate': 0.7,
                'advanced': 0.9,
                'expert': 1.0
            }[skill_level]
            total_match_percentage += proficiency_score
            total_matched += 1
            continue
        
        # Check related skills (fuzzy matching)
        fuzzy_match = find_related_skill(required_skill, candidate_skills)
        if fuzzy_match and fuzzy_match['similarity'] > 0.7:
            relatedness = fuzzy_match['similarity']
            proficiency_score = get_proficiency_score(fuzzy_match)
            total_match_percentage += (relatedness * proficiency_score * 0.6)
            total_matched += 0.5
            continue
    
    skill_score = (total_match_percentage / total_required) * 100
    return min(skill_score, 100)

# Example:
# Job requires: [React, TypeScript, Node.js]
# Candidate has: [React(advanced), JavaScript(expert), Vue(intermediate)]
# Skill score: ((0.9 + 0.7*0.6 + 0) / 3) * 100 = 51%
```

### 2.2 Skill Matching Matrix

```
┌─────────────────┬─────────────────┬────────────┐
│ Required Skill  │ Candidate Skill │ Match % │
├─────────────────┼─────────────────┼────────────┤
│ React           │ React(Advanced) │ 100% (0.9) │
│ TypeScript      │ JavaScript      │ 60% (0.6)  │
│ Node.js         │ None            │ 0%         │
├─────────────────┼─────────────────┼────────────┤
│ Average         │                 │ 53%        │
└─────────────────┴─────────────────┴────────────┘
```

### 2.3 Skill Relatedness Mapping

```json
{
  "react": {
    "related": ["vue", "angular", "javascript"],
    "similarity": [0.85, 0.80, 0.95]
  },
  "typescript": {
    "related": ["javascript", "python"],
    "similarity": [0.90, 0.65]
  },
  "node.js": {
    "related": ["javascript", "python", "go"],
    "similarity": [0.95, 0.70, 0.75]
  }
}
```

---

## 3. Experience Level Scoring (30%)

### 3.1 Experience Gap Analysis

```python
def calculate_experience_score(job_experience_range, candidate_experience):
    """
    Score: 0-100
    - Perfect match: 100
    - 10% over-qualified: 95
    - 25% under-qualified: 70
    - 50% under-qualified: 40
    """
    
    min_exp, max_exp = job_experience_range  # (years)
    candidate_exp = candidate_experience     # (years)
    
    if candidate_exp >= min_exp and candidate_exp <= max_exp:
        return 100  # Perfect fit
    
    if candidate_exp > max_exp:
        # Over-qualified
        excess = candidate_exp - max_exp
        penalty_per_year = 5
        score = max(95, 100 - (excess * penalty_per_year))
        return score
    
    else:  # Under-qualified
        deficit = min_exp - candidate_exp
        max_deficit = max_exp - min_exp
        
        if deficit >= max_deficit:
            return 40  # Way too junior
        
        score = 100 - ((deficit / max_deficit) * 60)
        return max(40, score)

# Examples:
# Job: 5-8 years
# - Candidate: 6 years   → 100 (perfect)
# - Candidate: 9 years   → 95 (over-qualified)
# - Candidate: 3 years   → 70 (under-qualified)
# - Candidate: 1 year    → 40 (way too junior)
```

### 3.2 Experience Calculation

```python
def get_total_experience(candidate):
    """Calculate total years of experience"""
    total_years = 0
    
    for job in candidate.experience:
        start = parse_date(job.start_date)
        end = parse_date(job.end_date) if job.end_date else datetime.now()
        years = (end - start).days / 365.25
        total_years += years
    
    return round(total_years, 1)
```

---

## 4. Location Proximity Scoring (20%)

### 4.1 Geospatial Calculation

```python
def calculate_location_score(job_coordinates, candidate_coordinates, 
                            job_location_requirement, candidate_willingness):
    """
    Score: 0-100
    - Same city: 100
    - <50km: 90
    - 50-100km: 70
    - 100-200km: 50
    - >200km: 0
    - Remote job with candidate remote preference: 100
    """
    
    if job_location_requirement == 'remote' and candidate_willingness['remote']:
        return 100
    
    distance = calculate_distance(
        job_coordinates,
        candidate_coordinates
    )  # in km
    
    score_table = {
        0: 100,        # Same location
        50: 90,        # <50km
        100: 70,       # <100km
        200: 50,       # <200km
        float('inf'): 0  # >200km
    }
    
    for threshold, score in sorted(score_table.items()):
        if distance <= threshold:
            return score
    
    return 0

def calculate_distance(coord1, coord2):
    """
    Calculate distance using Haversine formula
    coord1, coord2: (lat, lon) tuples
    Returns: distance in km
    """
    from math import radians, cos, sin, asin, sqrt
    
    lon1, lat1 = coord1
    lon2, lat2 = coord2
    
    lon1, lat1, lon2, lat2 = map(radians, [lon1, lat1, lon2, lat2])
    dlon = lon2 - lon1
    dlat = lat2 - lat1
    a = sin(dlat/2)**2 + cos(lat1) * cos(lat2) * sin(dlon/2)**2
    c = 2 * asin(sqrt(a))
    r = 6371  # Earth's radius in km
    return c * r
```

### 4.2 Location Preference Handling

```python
def get_location_willingness(candidate):
    """
    Returns candidate's location preferences:
    {
        'remote': bool,
        'hybrid': bool,
        'onsite': bool,
        'willing_to_relocate': bool,
        'target_locations': [list of cities]
    }
    """
```

---

## 5. Culture Fit Scoring (10%)

### 5.1 Culture Fit Calculation

```python
def calculate_culture_fit_score(job_culture, candidate_values, 
                                job_industry, candidate_interests):
    """
    Score: 0-100 based on alignment
    - Matching values: +30
    - Matching industry: +25
    - Company size preference: +25
    - Work style alignment: +20
    """
    
    score = 0
    
    # Values alignment
    matching_values = len(
        set(job_culture['values']) & set(candidate_values)
    )
    value_score = (matching_values / len(job_culture['values'])) * 30
    score += value_score
    
    # Industry interest
    if job_industry in candidate_interests:
        score += 25
    elif job_industry in candidate_interests.get('related', []):
        score += 12
    
    # Company size preference
    job_size = job_culture['company_size']
    if job_size in candidate_values.get('preferred_company_size', []):
        score += 25
    
    # Work style
    work_style_match = calculate_work_style_alignment(
        job_culture['work_style'],
        candidate_values.get('work_style_preference', {})
    )
    score += work_style_match * 20
    
    return min(score, 100)
```

### 5.2 Culture Attributes

```json
{
  "job_culture": {
    "values": ["innovation", "collaboration", "transparency"],
    "company_size": "startup",
    "work_style": "flexible"
  },
  "candidate_culture": {
    "values": ["innovation", "growth", "work-life-balance"],
    "preferred_company_size": ["startup", "scale-up"],
    "work_style_preference": "flexible"
  }
}
```

---

## 6. Final Match Score Calculation

### 6.1 Weighted Scoring

```python
def calculate_final_match_score(skill_score, experience_score, 
                               location_score, culture_score):
    """
    Final Score = (Skill×0.4) + (Exp×0.3) + (Location×0.2) + (Culture×0.1)
    
    Returns: 0-100
    """
    weights = {
        'skill': 0.4,
        'experience': 0.3,
        'location': 0.2,
        'culture': 0.1
    }
    
    final_score = (
        (skill_score * weights['skill']) +
        (experience_score * weights['experience']) +
        (location_score * weights['location']) +
        (culture_score * weights['culture'])
    )
    
    return round(final_score, 2)

# Example:
# Skill: 85, Experience: 70, Location: 100, Culture: 80
# Score = (85*0.4) + (70*0.3) + (100*0.2) + (80*0.1)
#       = 34 + 21 + 20 + 8
#       = 83
```

### 6.2 Match Overview Response

```json
{
  "match_id": "uuid",
  "overall_score": 83,
  "breakdown": {
    "skill_score": 85,
    "skill_percentage": 40,
    "experience_score": 70,
    "experience_percentage": 30,
    "location_score": 100,
    "location_percentage": 20,
    "culture_score": 80,
    "culture_percentage": 10
  },
  "details": {
    "matching_skills": ["React", "TypeScript"],
    "missing_skills": ["GraphQL"],
    "skill_match_percentage": 67,
    "experience_gap": "1 year under-qualified",
    "distance": "45 km",
    "location_type": "onsite"
  }
}
```

---

## 7. Scoring Thresholds & Actions

```
Score Range    | Action                | Priority
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
90-100         | Highlight (★★★)      | P0 - Hot match
80-89          | Recommend            | P1 - Good match
70-79          | Show in results       | P2 - Possible match
60-69          | Low priority          | P3 - Weak match
<60            | Don't show            | P4 - No match
```

---

## 8. Search Score Boosting

### Boost Factors

```python
def apply_boost_factors(base_score, candidate, job):
    """
    Apply multipliers to base score based on:
    - Evaluation scores (verified skills)
    - Recent activity (last login, actions)
    - Perfect skill match
    - Location flexibility
    """
    
    boost = 1.0
    
    # Evaluation boost (up to +10%)
    if hasattr(candidate, 'evaluations'):
        avg_eval_score = average(candidate.evaluations.scores) / 10
        boost += (avg_eval_score * 0.1)
    
    # Perfect skill match (up to +5%)
    if all_required_skills_match(candidate.skills, job.requirements):
        boost += 0.05
    
    # Recent activity boost (2% per last 7 days)
    days_since_activity = days_ago(candidate.last_login)
    if days_since_activity <= 7:
        boost += 0.02
    
    final_score = min(base_score * boost, 100)
    return final_score
```

---

## 9. Performance Optimization

### Caching

```python
# Cache matching scores for 24 hours
# Re-calculate when:
# - Candidate updates profile
# - Candidate completes evaluation
# - Job is updated
# - Skills are added/removed

CACHE_DURATION = 24 * 60 * 60  # 24 hours
CACHE_KEY = f"match:{candidate_id}:{job_id}"
```

### Batch Processing

```python
def batch_calculate_matches(candidate_id, limit=100):
    """
    Process up to 100 job matches for a candidate
    in a background job (not real-time)
    """
    jobs = get_published_jobs(limit=limit)
    
    matches = []
    for job in jobs:
        score = calculate_match_score(candidate_id, job.id)
        if score >= MIN_THRESHOLD:
            matches.append({
                'job_id': job.id,
                'score': score
            })
    
    save_matches_to_db(matches)
```

---

## 10. A/B Testing Weights

For continuous improvement, test different weight combinations:

```python
WEIGHT_VARIANTS = {
    'control': {           # Current
        'skill': 0.4,
        'experience': 0.3,
        'location': 0.2,
        'culture': 0.1
    },
    'skill_focused': {     # Variant A
        'skill': 0.5,
        'experience': 0.25,
        'location': 0.15,
        'culture': 0.1
    },
    'experience_focused': {  # Variant B
        'skill': 0.35,
        'experience': 0.40,
        'location': 0.15,
        'culture': 0.1
    }
}
```

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**Algorithm Status:** Production Ready
