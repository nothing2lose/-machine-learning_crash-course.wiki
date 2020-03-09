https://developers.google.com/machine-learning/crash-course/framing/ml-terminology

**classification model**
A type of machine learning model for distinguishing among two or more discrete classes. For example, a natural language processing classification model could determine whether an input sentence was in French, Spanish, or Italian. Compare with regression model.


* 모델을 구분하는 단위 
* 위에서는 **자연어 처리 모델** 은 프랑스어, 스페인어, 이탈이아어로 분류 할 수 있다.

**feature**
An input variable used in making predictions.
* 예측에 사용되는 입력 변수


**example**
One row of a dataset. An example contains one or more features and possibly a label. See also labeled example and unlabeled example.

* 하나 이상의 feature을 갖으며 레이블링이 가능한 하나의 row 데이터 셋

**label**
In supervised learning, the "answer" or "result" portion of an example. Each example in a labeled dataset consists of one or more features and a label. For instance, in a housing dataset, the features might include the number of bedrooms, the number of bathrooms, and the age of the house, while the label might be the house's price. In a spam detection dataset, the features might include the subject line, the sender, and the email message itself, while the label would probably be either "spam" or "not spam."

* 지도학습에서 **example**의 일부 **answer** 또는 **result**. 예로 집 dataset에서는 침실 수, 연식, 가격등이 된다.

**model**
The representation of what a machine learning system has learned from the training data. Within TensorFlow, model is an overloaded term, which can have either of the following two related meanings:

* The TensorFlow graph that expresses the structure of how a prediction will be computed.
* The particular weights and biases of that TensorFlow graph, which are determined by training.

* 지도 학습에서 머신러닝 시스템이 학습한 결과

**regression model**
A type of model that outputs continuous (typically, floating-point) values. Compare with classification models, which output discrete values, such as "day lily" or "tiger lily."

* 연속적인 값을 갖는 **model**(일반적으로 부동소숫점 값을 갖음)

**training**
The process of determining the ideal **parameters** comprising a model.

* 이상적인 파라미터 값을 찾아내는 과정




