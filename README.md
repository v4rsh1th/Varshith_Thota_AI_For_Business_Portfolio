# Applied AI Solutions for Business and Technology<br>
**Varshith Thota**<br>

## Reflection<br>

### What I learned across all modules<br>
This course covered machine learning from an end-to-end project in Chapter 1 to a working NLP model in Chapter 16. The biggest lesson I took away is that a single accuracy number rarely tells the whole story.<br>
- **Classification (MNIST):** A DummyClassifier that always predicted "not 5" scored about 91% accuracy, close to the SGD classifier's 95% to 96%. The confusion matrix showed the SGD model missed 1,891 of 5,421 actual 5s (recall 0.651). A Random Forest did much better, with an F1-score of 0.927 against 0.733 for SGD.<br>
- **SVM (Wine dataset):** The default RBF kernel (about 0.970) did not beat a scaled LinearSVC (about 0.977). After I tuned C and gamma with RandomizedSearchCV, the RBF SVC reached 0.993 in cross-validation and 0.978 on the test set. The kernel only helped once it was tuned.<br>
- **Decision Trees (moons dataset):** A single tuned tree scored 85.95%. Trees trained on 100-instance subsets dropped to about 80.6% each, but a forest voting across 1,000 of them reached 87.3%. This showed how averaging reduces the high variance of individual trees.<br>
- **Dimensionality Reduction (MNIST):** PCA is not a guaranteed win. It made my Random Forest about 3.5 times slower and dropped accuracy from 0.9705 to 0.9488, but it made the SGDClassifier about 2.8 times faster and raised accuracy from 0.874 to 0.8959. For visualization, t-SNE gave much clearer digit clusters than PCA, LLE, MDS, or LDA.<br>
- **Neural Networks (Keras MLP on MNIST):** Using a learning rate search, early stopping, and checkpoints, my best model reached 97.48% test accuracy, just short of the exercise's 98% goal.<br>
- **NLP (SMS spam classifier):** My Keras model reached 98.30% test accuracy, but always guessing "ham" would already score 86.64%. Spam recall of 88.59% (17 of 149 spam messages missed) was the more honest measure. The training curves also showed overfitting after about epoch 5.<br>

### Skills I developed<br>
- **Data preprocessing:** feature scaling in pipelines, train/validation/test splits, and text cleaning (lowercasing, removing punctuation and stopwords, tokenizing)<br>
- **Text representation:** Bag-of-Words with CountVectorizer (an 8,342-word vocabulary where only about 0.11% of matrix cells were non-zero) and padded word-index sequences for an Embedding layer<br>
- **Model tuning:** RandomizedSearchCV and GridSearchCV with cross-validation, and regularization hyperparameters such as max_leaf_nodes, max_depth, C, and gamma<br>
- **Evaluation:** confusion matrices, precision, recall, F1-score, ROC-AUC, and comparison against a baseline<br>
- **Visualization:** decision boundaries, precision-recall and ROC curves, t-SNE plots, training curves, and TensorBoard<br>
- **Deep learning:** building and training Keras Sequential models with callbacks for early stopping and checkpointing<br>
- **Debugging:** fixing NameError and missing-import issues after deleting chapter cells, and reloading MNIST so later exercises could run<br>

### How these projects prepare me for real-world ML tasks<br>
These projects trained me to question results before trusting them. Before calling a model good, I now check it against a baseline, look at recall on the minority class, and compare time and accuracy with and without a technique like PCA. That habit fits my work in data integration, where data quality and reconciliation matter more than a headline number. Several projects also connected directly to systems I work with. In the SVM and Decision Tree projects, I described how IT tickets in a tool like ServiceNow could be routed to the right support group using TF-IDF features with a LinearSVC, or with a decision tree whose if/then rules support managers can read and adjust.<br>

## AI Statement<br>
I used Generative AI as a coding, debugging, and explanation aid throughout this course. In Google Colab, I used Gemini to generate starting code, such as the digit 3 classifier, the NLP preprocessing function, the Bag-of-Words step, and the Keras model. I also used it to fix errors like missing imports (DecisionTreeClassifier, NumPy) and to get TensorBoard running. I used Claude to break down assignment steps, review code, trim notebooks, write the neural network visualization code, and explain concepts such as the precision-recall trade-off and why an Embedding layer needs word-index sequences. Claude's reviews caught real problems, such as reused variable names (cm and thresholds) and a model that was trained but never used. I also used Claude to help assemble this portfolio README from my notebooks. I ran every cell myself in Google Colab and checked that the outputs matched my explanations.<br>

## Projects completed in this course<br>
- Project 1 Chapter 1: Machine Learning Review<br>
- Project 2 Chapter 3: Classification<br>
- Project 3 Chapter 5: Support Vector Machines<br>
- Project 4 Chapter 6: Decision Trees<br>
- Project 5 Chapter 8: Dimensionality Reduction<br>
- Project 6 Chapter 10: Artificial Neural Networks<br>
- Project 7 Chapter 16: Natural Language Processing<br>

## Link to the Project Notebooks<br>
[Link to Project on Google](https://drive.google.com/drive/folders/1LavVTA_jAJ8Q8swRIZvu8cbWnn3nSdkh?usp=sharing)<br>
