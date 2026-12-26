Project 4 of my Sapphire IQ AI/ML internship done ✅

E-Commerce Customer Purchase Prediction Using Logistic Regression — 10,000 ShopSmart customer sessions analysed to predict who will buy and who will leave.

Key findings:
• 64.8% of sessions end in a purchase; Premium members convert best (72.1% vs 61.0% for new members)
• Email traffic converts at 70.1% — the best channel; mobile is 61% of traffic but converts worst (63.6%)
• Items in cart is the strongest purchase signal, followed by cart value and Premium membership
• The longer since a customer's last visit, the less likely they are to buy

Model results (2,000-session test set):
• Accuracy 70.35% | Precision 72.60% | Recall 87.11% | F1 0.792 | ROC-AUC 0.740
• The model catches ~87 of every 100 actual buyers — built for targeting offers before customers leave

Built with Python, Pandas, Scikit-learn: median/mode imputation, IQR outlier clipping, one-hot encoding, feature scaling, 5-fold CV model selection, and a saved prediction pipeline that scores new customers with purchase probability + intent segment.

GitHub: <REPO_URL>

#MachineLearning #LogisticRegression #DataScience #AI #SapphireIQ #Internship #Ecommerce #Python
