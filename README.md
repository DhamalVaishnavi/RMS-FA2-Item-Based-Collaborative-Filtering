# Item-Based Collaborative Filtering Recommendation System

## Project Overview
This project implements Item-Based Collaborative Filtering for movie recommendations using the MovieLens 100K dataset.

## Research Paper
Sarwar, B., Karypis, G., Konstan, J., & Riedl, J. (2001). *Item-Based Collaborative Filtering Recommendation Algorithms.*

## Dataset
- Dataset: MovieLens 100K
- Total Ratings: 100,000
- Users: 943
- Movies: 1,682
- Training Data: 80,000
- Testing Data: 20,000

## Algorithms Implemented
- Global Mean
- Item Mean
- Item-Based Cosine Similarity
- Adjusted Cosine Similarity
- User-Based Pearson Similarity

## Results

| Method | MAE | RMSE |
|---|---:|---:|
| Global Mean | 0.9420 | 1.1239 |
| Item Mean | 0.8123 | 1.0210 |
| Item-Based Cosine | 0.7572 | 0.9677 |
| Adjusted Cosine | 0.7245 | 0.9270 |
| User-Based Pearson | 0.7465 | 0.9528 |

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- MovieLens 100K Dataset

## Conclusion
Adjusted Cosine Similarity achieved the best MAE and RMSE among the evaluated methods on the main test split.

## Author
Vaishnavi Dhamal  
PRN: 126M1K012  
PCCOE Pune
