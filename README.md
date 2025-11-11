# Netflix Data Engineering & Analytics Pipeline


---

This initiative constructs a data infrastructure:

1. **Data Source:** Netflix content and user interaction datasets
2. **Data Lake:** AWS S3 serving as the central repository for unprocessed data
3. **Data Warehouse:** Snowflake providing enterprise-grade data warehousing capabilities
4. **Transformation Layer:** dbt enabling reproducible, version-controlled SQL transformations
5. **Reporting & Analytics:** Snowflake Worksheets / Advanced BI tools integration (optional)

---

## 📁 Project Organization

This project implements a **medallion architecture** with layered data processing:

- **Staging Layer** 
- **Dimensional Models** 
- **Fact Tables**
- **Analytics Marts** 
- **Custom Analyses**

See [PIPELINE_STRUCTURE.md](./PIPELINE_STRUCTURE.md) for detailed directory organization.

---


**Run transformations**
   dbt run
   dbt test

---


### Staging Tables

- `src_movies` - Movie metadata
- `src_ratings` - User ratings data
- `src_tags` - User-generated tags
- `src_genome_scores` - Movie genome relevance scores
- `src_links` - External database links
- `src_genome_tags` - Genome tag definitions

### Dimensional Tables

- `dim_movies` - Movie dimension with enriched data
- `dim_users` - User dimension
- `dim_movies_with_tags` - Movie-tag associations
- `dim_genome_tags` - Genome tag lookup

### Fact Tables

- `fct_ratings` - Fact table for user ratings
- `fct_genome_scores` - Fact table for genome relevance

### Analytics Marts

- `mart_movie_releases` - Movie release timeline analytics
