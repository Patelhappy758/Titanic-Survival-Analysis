<html>
<html lang="en">
<head>
  <meta charset="utf-8" />
</head>
<body>

  <h1>🚢 Titanic Data Preprocessing & Feature Engineering</h1>

  <p>
    A step-by-step project on the <strong>Titanic dataset</strong> that focuses on 
    <em>data cleaning, preprocessing, feature engineering, and encoding</em> 
    to prepare data for machine learning models.
  </p>

  <hr>

  <h2>🔍 Project Overview</h2>
  <ul>
    <li>Handling missing values (<code>Age</code>, <code>Embarked</code>, <code>Cabin</code>)</li>
    <li>Feature extraction (<code>Title</code> from Name)</li>
    <li>Creating new features (<code>FamilySize</code>, <code>IsAlone</code>)</li>
    <li>Binning continuous variables (<code>AgeBand</code>, <code>FareBand</code>)</li>
    <li>Encoding categorical variables (<code>Sex</code>, <code>Embarked</code>, <code>Title</code>)</li>
    <li>Preparing dataset for model training</li>
  </ul>

  <hr>

  <h2>📂 Dataset</h2>
  <p>
    <strong>Dataset:</strong> 
    <a href="https://www.kaggle.com/competitions/titanic/data" target="_blank" rel="noopener">
      Titanic: Machine Learning from Disaster (Kaggle)
    </a>
  </p>
  <ol>
    <li>Download <code>train.csv</code> and <code>test.csv</code> from Kaggle</li>
    <li>Place them in your project folder</li>
    <li>Update paths if running in Jupyter Notebook</li>
  </ol>

  <hr>

  <h2>🧹 Preprocessing Steps</h2>
  <ul>
    <li><strong>Missing Values</strong> — Fill <code>Age</code> with median, <code>Embarked</code> with mode, drop <code>Cabin</code></li>
    <li><strong>Extract Title</strong> — <code>Mr, Mrs, Miss, Master, Rare</code></li>
    <li><strong>Family Features</strong> — <code>FamilySize = SibSp + Parch + 1</code>, <code>IsAlone</code></li>
    <li><strong>Binning</strong> — Convert continuous <code>Age</code> and <code>Fare</code> into categories</li>
    <li><strong>Encoding</strong> — Use <code>LabelEncoder</code> for categorical features</li>
  </ul>
  <h2>🛠️ Tools Used</h2>
  <ul>
    <li>🐍 Python (Pandas, NumPy, Scikit-learn)</li>
    <li>📓 Jupyter Notebook</li>
    <li>📂 Titanic Kaggle Dataset</li>
  </ul>

  <hr>
  <hr>

  <footer>
    <p>Made with ❤️ by <strong>Happy Patel</strong></p>
    
  </footer>

</body>
</html>
