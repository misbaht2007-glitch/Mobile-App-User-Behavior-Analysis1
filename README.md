# Mobile-App-User-Behavior-Analysis1
# Mobile App User Behaviour Analysis (K-Means Clustering)

Segments mobile app users into behavioural groups using unsupervised learning, mirroring the structure of a
classic K-Means project (simple 2-feature warm-up -> scaled multi-feature segmentation -> naming segments -> predicting new users).

## Project structure
```
generate_data.py                           # builds the synthetic dataset
build_notebook.py                          # (optional) regenerates the notebook
Mobile_App_User_Behaviour_KMeans.ipynb     # main executed notebook
kmeans_analysis.py                         # same pipeline as a script
predict_new_user.py                        # predict segment for a new user
requirements.txt
data/Mobile_App_User_Behaviour.csv         # 500 users x 8 columns
models/kmeans_user_segments.joblib         # scaler + model + segment names
outputs/                                   # plots + segmented CSVs
```

## Dataset columns
| Column | Description |
|---|---|
| User_ID | Unique user id |
| Age | User age |
| Daily_Sessions | App opens per day |
| Avg_Session_Duration_Min | Minutes per session |
| Monthly_Spend_USD | In-app purchases / subscription spend |
| Features_Used | Distinct app features used |
| Notification_Open_Rate_Pct | % of push notifications opened |
| Days_Since_Last_Open | Recency of last app open |

## Run
```bash
pip install -r requirements.txt
python generate_data.py
python kmeans_analysis.py
python predict_new_user.py 24 18 35 40 14 70 1
jupyter notebook Mobile_App_User_Behaviour_KMeans.ipynb
```

## Method
1. MinMax-scale all features (K-Means is distance based).
2. Elbow method + silhouette score to explore k (silhouette peaks at k=4; k=5 chosen for interpretability).
3. Fit K-Means (k=5), profile each cluster, assign business names.
4. Visualise with scatter, PCA and a heatmap; save model; predict new users.

## Segments
| Segment | Action |
|---|---|
| Power Users | Loyalty rewards, referrals |
| Engaged Free Users | Convert to paid |
| Premium Spenders | Exclusive bundles, premium support |
| Casual Browsers | Onboarding and feature discovery |
| Dormant / Churn-Risk | Win-back campaigns |

Note: data is synthetic, so results demonstrate the method, not real user behaviour.
