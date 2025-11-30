# GonggamReco-project

GonggamReco is a multi-media recommendation system that helps users discover movies, books, music, and manhwa based on their interests. It provides intelligent, personalized suggestions using a combination of search and content similarity.

## Project Summary

For the **movies module**, we:

- Collected a large dataset from TMDB (1.3M movies)
- Cleaned and processed it to remove duplicates, fill missing values, and standardize genres, keywords, and overviews
- Built a **content-based recommendation engine** using TF-IDF vectorization on genres, keywords, and overview text
- Implemented **fuzzy search** to handle approximate queries like "harry pot"
- Created a **NearestNeighbors model** to find similar movies based on content similarity
- Saved the cleaned dataset, vectorizer, and model for quick future use

The system is **extensible** to integrate books, music, and manhwa. Users can search across different media types, and cross-recommendation will suggest items from multiple categories based on a single query.

Ultimately, GonggamReco aims to make exploring new media **fun, fast, and accurate**, serving as a one-stop discovery tool for entertainment.

## Folder Structure

