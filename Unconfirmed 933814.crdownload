
import streamlit as st
import pandas as pd
import numpy as np
from sklearn.ensemble import RandomForestClassifier

# ------------------------------------------------------------
# PAGE CONFIG
# ------------------------------------------------------------

st.set_page_config(
    page_title="स्मार्ट सातारा शेतकरी",
    page_icon="🌱",
    layout="wide"
)

# ------------------------------------------------------------
# DATA
# ------------------------------------------------------------

data = {

"taluka_code":[
1,1,2,3,4,4,5,6,7,8,8,
9,9,10,10,11,11,6,7,5,3,2
],

"N":[
80,75,70,65,85,80,75,70,60,55,50,
40,35,45,40,50,55,65,60,70,75,68
],

"P":[
40,38,35,32,45,42,40,35,30,28,25,
22,20,25,22,28,30,35,30,38,40,34
],

"K":[
40,38,35,30,45,42,40,35,30,28,25,
20,18,22,20,25,28,32,30,38,35,34
],

"temperature":[
20,21,22,23,25,26,24,25,26,28,29,
31,32,30,31,28,27,25,26,22,23,21
],

"humidity":[
85,82,80,78,75,72,76,70,65,60,55,
45,42,48,45,55,58,65,70,78,80,82
],

"ph":[
6.2,6.4,6.3,6.5,6.8,6.6,6.5,6.7,6.8,
7.0,6.9,7.2,7.0,7.1,7.3,6.9,6.8,
6.7,6.6,6.4,6.3,6.2
],

"rainfall":[
5500,5200,3500,2800,1100,1000,900,850,
700,600,550,500,480,520,500,650,700,
800,750,1000,2500,3200
],

"crop":[
"भात","भात","भात","भात",
"ऊस","ऊस","भात","ज्वारी",
"ज्वारी","बाजरी","बाजरी",
"बाजरी","ज्वारी","बाजरी","ज्वारी",
"बाजरी","ज्वारी","ज्वारी",
"सोयाबीन","भुईमूग","भात","भात"
]
}

df = pd.DataFrame(data)

# ------------------------------------------------------------
# MODEL
# ------------------------------------------------------------

X = df.drop("crop", axis=1)
y = df["crop"]

model = RandomForestClassifier(
    n_estimators=200,
    random_state=42
)

model.fit(X,y)

# ------------------------------------------------------------
# CUSTOM CSS
# ------------------------------------------------------------

st.markdown("""
<style>

.stApp {

    background:
    linear-gradient(
        rgba(235,250,238,0.92),
        rgba(225,247,231,0.95)
    );

}

/* Header */

.header {

    background: linear-gradient(
        135deg,
        #14532d,
        #16a34a
    );

    padding: 35px;

    border-radius: 0px 0px 30px 30px;

    text-align: center;

    color: white;

    box-shadow: 0px 8px 25px rgba(0,0,0,0.15);

}

.header h1 {

    font-size: 42px;

    margin-bottom: 5px;

}

.header p {

    font-size: 20px;

}

/* Cards */

.card {

    background: rgba(255,255,255,0.80);

    padding: 22px;

    border-radius: 18px;

    box-shadow: 0px 5px 20px rgba(0,0,0,0.08);

    margin-bottom: 20px;

}

/* Section */

.section-title {

    font-size: 26px;

    font-weight: bold;

    color: #166534;

    margin-top: 20px;

}

/* Button */

.stButton > button {

    background: linear-gradient(
        90deg,
        #15803d,
        #22c55e
    );

    color: white;

    border: none;

    border-radius: 12px;

    height: 55px;

    font-size: 20px;

    font-weight: bold;

    box-shadow: 0px 5px 15px rgba(0,0,0,0.15);

}

.stButton > button:hover {

    background: linear-gradient(
        90deg,
        #166534,
        #16a34a
    );

    color: white;

}

/* Result */

.result {

    background: linear-gradient(
        135deg,
        #dcfce7,
        #bbf7d0
    );

    padding: 25px;

    border-radius: 20px;

    text-align: center;

    font-size: 27px;

    font-weight: bold;

    color: #14532d;

    box-shadow: 0px 5px 20px rgba(0,0,0,0.12);

}

/* Footer */

.footer {

    text-align: center;

    padding: 25px;

    color: #166534;

}

</style>
""", unsafe_allow_html=True)

# ------------------------------------------------------------
# HEADER
# ------------------------------------------------------------

st.markdown("""
<div class="header">

<h1>🌱 स्मार्ट पीक शिफारस प्रणाली</h1>

<p>📍 सातारा जिल्ह्यातील शेतकऱ्यांसाठी</p>

<p>🤖 Machine Learning आधारित स्मार्ट शेती</p>

</div>
""", unsafe_allow_html=True)

# ------------------------------------------------------------
# INTRO
# ------------------------------------------------------------

st.markdown(
"""
<div class="card">

<h3>🌾 आपल्या शेतासाठी योग्य पीक निवडा</h3>

<p>
मातीतील पोषक घटक, तापमान, आर्द्रता, pH,
पर्जन्यमान आणि तालुका यांचा विचार करून
ही प्रणाली योग्य पिकाची शिफारस करते.
</p>

</div>
""",
unsafe_allow_html=True
)

# ------------------------------------------------------------
# TALUKA
# ------------------------------------------------------------

st.markdown(
'<div class="section-title">📍 तुमचे ठिकाण निवडा</div>',
unsafe_allow_html=True
)

talukas = {

"सातारा":6,
"कराड":4,
"वाई":5,
"महाबळेश्वर":1,
"फलटण":8,
"माण":9,
"खटाव":10,
"कोरेगाव":7,
"पाटण":3,
"जावळी":2,
"खंडाळा":11

}

selected_taluka = st.selectbox(
"तालुका निवडा",
list(talukas.keys())
)

taluka_code = talukas[selected_taluka]

# ------------------------------------------------------------
# INPUT SECTION
# ------------------------------------------------------------

st.markdown(
'<div class="section-title">🌱 मातीची माहिती</div>',
unsafe_allow_html=True
)

col1,col2,col3 = st.columns(3)

with col1:

    N = st.number_input(
        "🧪 नायट्रोजन (N)",
        0.0,
        200.0,
        50.0
    )

    P = st.number_input(
        "🧪 फॉस्फरस (P)",
        0.0,
        200.0,
        40.0
    )

    K = st.number_input(
        "🧪 पोटॅशियम (K)",
        0.0,
        200.0,
        40.0
    )

with col2:

    temperature = st.number_input(
        "🌡️ तापमान (°C)",
        0.0,
        50.0,
        25.0
    )

    humidity = st.number_input(
        "💧 आर्द्रता (%)",
        0.0,
        100.0,
        70.0
    )

with col3:

    ph = st.number_input(
        "🧪 जमिनीचा pH",
        0.0,
        14.0,
        6.5
    )

    rainfall = st.number_input(
        "🌧️ पर्जन्यमान (mm)",
        0.0,
        6000.0,
        800.0
    )

# ------------------------------------------------------------
# BUTTON
# ------------------------------------------------------------

st.write("")

if st.button(
    "🌾 पीक शिफारस करा",
    use_container_width=True
):

    input_data = pd.DataFrame({

        "taluka_code":[taluka_code],

        "N":[N],

        "P":[P],

        "K":[K],

        "temperature":[temperature],

        "humidity":[humidity],

        "ph":[ph],

        "rainfall":[rainfall]

    })

    prediction = model.predict(input_data)

    crop = prediction[0]

    # RESULT

    st.markdown(
        f"""
        <div class="result">

        🌱 शिफारस केलेले पीक

        <br><br>

        🌾 {crop}

        <br>

        <small>📍 {selected_taluka}, सातारा</small>

        </div>
        """,
        unsafe_allow_html=True
    )

    st.success(
        "ही शिफारस तुमच्या दिलेल्या माती व हवामानाच्या माहितीवर आधारित आहे."
    )

# ------------------------------------------------------------
# FOOTER
# ------------------------------------------------------------

st.markdown("""
<div class="footer">

🌱 स्मार्ट सातारा शेतकरी

<br>

सातारा जिल्ह्यासाठी Machine Learning आधारित पीक शिफारस प्रणाली

<br><br>

© 2026 Smart Crop Recommendation System

</div>
""", unsafe_allow_html=True)

