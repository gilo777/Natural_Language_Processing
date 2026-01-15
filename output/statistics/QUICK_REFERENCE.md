# Quick Reference: Key Findings

## 🎯 Main Result (Combined Model)
**Modern Hebrew shows mixed similarity patterns depending on feature type:**
- **Morphological features:** 52-78% Biblical (varies by sub-genre)
- **Syntactic features:** 78-86% Mishnaic (varies by sub-genre)
- **Combined model (best accuracy):** 40-78% Biblical (varies by sub-genre)

## 📊 Model Performance (10-Fold CV Accuracy)
| Model Type | Accuracy | Performance |
|------------|----------|-------------|
| **Combined** | 80.07% | ⭐ Best |
| **Morphological** | 78.25% | ⭐ Very Good |
| **Syntactic** | 55.73% | ⚠️ Moderate |
| **Lexical** | 50.29% | ❌ Poor (random) |

## 📊 Results by Model Type and Sub-Genre

### Morphological Model (78% CV Accuracy)
| Sub-Genre | Biblical | Mishnaic | Conclusion |
|-----------|----------|----------|------------|
| Blogs | 77.92% | 22.08% | **BIBLICAL** |
| Forums | 68.33% | 31.67% | **BIBLICAL** |
| Literature | 52.00% | 48.00% | **BALANCED** |
| Medical | 56.67% | 43.33% | **BIBLICAL** |
| News | 56.42% | 43.58% | **BIBLICAL** |

### Syntactic Model (56% CV Accuracy)
| Sub-Genre | Biblical | Mishnaic | Conclusion |
|-----------|----------|----------|------------|
| Blogs | 17.33% | 82.67% | **MISHNAIC** |
| Forums | 17.83% | 82.17% | **MISHNAIC** |
| Literature | 14.33% | 85.67% | **MISHNAIC** |
| Medical | 21.25% | 78.75% | **MISHNAIC** |
| News | 19.08% | 80.92% | **MISHNAIC** |

### Combined Model (80% CV Accuracy - Best)
| Sub-Genre | Biblical | Mishnaic | Conclusion |
|-----------|----------|----------|------------|
| Blogs | 77.67% | 22.33% | **BIBLICAL** |
| Forums | 65.00% | 35.00% | **BIBLICAL** |
| Literature | 46.17% | 53.83% | **MISHNAIC** |
| Medical | 43.83% | 56.17% | **MISHNAIC** |
| News | 40.42% | 59.58% | **MISHNAIC** |

## 📏 Distribution Distance Metrics

### Euclidean Distance (Magnitude-Based)
| Sub-Genre | Distance to Bible | Distance to Mishna | Closer To |
|-----------|-------------------|-------------------|-----------|
| Blogs | 1.28 | 3.82 | **BIBLICAL** |
| Forums | 1.85 | 3.66 | **BIBLICAL** |
| Literature | 2.59 | 3.75 | **BIBLICAL** |
| Medical | 1.76 | 3.09 | **BIBLICAL** |
| News | 1.92 | 3.16 | **BIBLICAL** |

**Finding:** All Modern sub-genres are closer to Biblical Hebrew by Euclidean distance.

### Cosine Distance (Direction-Based)
| Sub-Genre | Distance to Bible | Distance to Mishna | Closer To |
|-----------|-------------------|-------------------|-----------|
| Blogs | 0.66 | 1.83 | **BIBLICAL** |
| Forums | 1.21 | 1.53 | **BIBLICAL** |
| Literature | 1.53 | 1.26 | **MISHNAIC** |
| Medical | 1.49 | 1.16 | **MISHNAIC** |
| News | 1.52 | 1.15 | **MISHNAIC** |

**Finding:** Euclidean distance (magnitude) shows all genres closer to Biblical. Cosine distance (direction) shows formal genres (literature, medical, news) closer to Mishnaic.

## 📈 Key Statistics

### Sentence Length
- **Bible:** 17.08 words
- **Mishna:** 65.99 words  
- **Modern:** 9.88-21.68 words → **Closer to Bible**

### Tree Depth
- **Bible:** 4.77
- **Mishna:** 6.24
- **Modern:** 3.27-5.70 → **Closer to Bible**

### V1 Structures (Verb before Subject)
- **Bible:** 44.99%
- **Mishna:** 19.62%
- **Modern:** 9.75-25.96% → **Lower than both**

### V2 Structures (Verb after Subject)
- **Bible:** 13.25%
- **Mishna:** 39.73%
- **Modern:** 44.23-56.55% → **More like Mishna**

## ✅ Key Insights

1. **Feature Type Matters:** Different linguistic features tell different stories:
   - **Morphological features** (word forms, POS ratios) → Biblical similarity
   - **Syntactic features** (sentence structure, V1/V2) → Mishnaic similarity

2. **Best Model (Combined):** Shows nuanced results:
   - **Blogs & Forums:** More Biblical (65-78%)
   - **Literature, Medical, News:** More Mishnaic (53-60%)

3. **Lexical Model:** Poor performance (50% = random), not informative

## 🔍 Interpretation
The **morphological** and **syntactic** features give **opposite conclusions**, suggesting Modern Hebrew has:
- **Biblical-like word forms** (morphology)
- **Mishnaic-like sentence structures** (syntax)

The **combined model** (most accurate) shows **genre-dependent patterns**, with informal genres (blogs/forums) more Biblical and formal genres (news/literature/medical) more Mishnaic.

**Distance Metrics** confirm this pattern:
- **Euclidean distance** (magnitude-based) → All genres closer to Biblical
- **Cosine distance** (direction-based) → Formal genres closer to Mishnaic
- This suggests Modern Hebrew has Biblical-like feature magnitudes but Mishnaic-like feature patterns in formal writing.

---

*See RESEARCH_SUMMARY.md for detailed analysis*