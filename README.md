import streamlit as st
from datetime import datetime

# --------------------------------
# PAGE CONFIGURATION
# --------------------------------

st.set_page_config(
    page_title="AI Healthcare Assistant",
    page_icon="🏥",
    layout="wide"
)

# --------------------------------
# CUSTOM DESIGN
# --------------------------------

st.markdown("""
<style>
.main {
    background-color: #f4f8fc;
}
h1 {
    color: #0879bd;
}
h2, h3 {
    color: #174a75;
}
.stButton>button {
    background-color: #0879bd;
    color: white;
    border-radius: 8px;
}
</style>
""", unsafe_allow_html=True)

# --------------------------------
# HEADER
# --------------------------------

st.title("🏥 AI-Based Healthcare Assistance")
st.subheader("Health Monitoring and Risk Prediction System")

st.info(
    "Educational project: This application provides "
    "basic health information. It does not diagnose "
    "diseases or replace medical professionals."
)

# --------------------------------
# SIDEBAR
# --------------------------------

st.sidebar.title("🏥 Navigation")

page = st.sidebar.radio(
    "Select Module",
    [
        "Home",
        "Health Monitoring",
        "Risk Prediction",
        "Healthcare Chatbot",
        "Dashboard",
        "About Project"
    ]
)

st.sidebar.markdown("---")
st.sidebar.caption("AI Healthcare Assistance Project")

# --------------------------------
# HOME PAGE
# --------------------------------

if page == "Home":

    st.header("Welcome to AI Healthcare Assistance")

    st.write("""
    This project helps users understand basic health
    information through a simple interactive interface.

    Main features:
    """)

    col1, col2 = st.columns(2)

    with col1:
        st.success("❤️ Health Monitoring")
        st.info("🤖 Healthcare Chatbot")

    with col2:
        st.warning("📊 Health Risk Assessment")
        st.success("📈 Health Dashboard")

    st.markdown("---")

    st.subheader("Project Objective")

    st.write("""
    The main objective is to develop a beginner-friendly
    healthcare assistance system using Python and Streamlit.
    """)

# --------------------------------
# HEALTH MONITORING
# --------------------------------

elif page == "Health Monitoring":

    st.header("❤️ Health Monitoring")

    st.write("Enter sample health measurements below.")

    temperature = st.number_input(
        "Body Temperature (°C)",
        min_value=30.0,
        max_value=45.0,
        value=37.0,
        step=0.1
    )

    heart_rate = st.number_input(
        "Heart Rate (BPM)",
        min_value=30,
        max_value=220,
        value=75
    )

    oxygen = st.number_input(
        "Oxygen Level (SpO2 %)",
        min_value=50,
        max_value=100,
        value=98
    )

    if st.button("Check Health Measurements"):

        st.subheader("Measurement Results")

        st.metric("Temperature", f"{temperature} °C")
        st.metric("Heart Rate", f"{heart_rate} BPM")
        st.metric("Oxygen Level", f"{oxygen}%")

        if oxygen <= 92:
            st.error(
                "Low oxygen reading. Seek urgent medical assessment."
            )

        elif temperature >= 39:
            st.warning(
                "High temperature reading. Contact a healthcare professional."
            )

        else:
            st.info(
                "Measurements recorded for this session. "
                "Interpretation depends on age, health and circumstances."
            )

        st.caption(
            "A single measurement cannot establish whether someone is healthy."
        )

# --------------------------------
# RISK PREDICTION
# --------------------------------

elif page == "Risk Prediction":

    st.header("📊 Basic Health Risk Assessment")

    st.write(
        "Select the symptoms you are experiencing "
        "to receive a basic safety assessment."
    )

    fever = st.checkbox("Fever")
    cough = st.checkbox("Cough")
    headache = st.checkbox("Headache")
    tiredness = st.checkbox("Tiredness")
    breathing = st.checkbox("Difficulty breathing")
    chest_pain = st.checkbox("Chest pain")
    fainting = st.checkbox("Fainting or severe dizziness")

    st.markdown("---")

    if st.button("Predict Health Risk"):

        symptoms = [
            fever,
            cough,
            headache,
            tiredness,
            breathing,
            chest_pain,
            fainting
        ]

        symptom_count = sum(symptoms)

        st.subheader("Assessment Result")

        # Emergency warning symptoms
        if breathing or chest_pain or fainting:

            st.error(
                "URGENT: These symptoms can indicate a serious "
                "medical problem. Seek emergency medical help now."
            )

        elif symptom_count >= 3:

            st.warning(
                "Several symptoms selected. Arrange a medical "
                "assessment, especially if symptoms are worsening."
            )

        elif symptom_count > 0:

            st.info(
                "Some symptoms selected. Monitor how you feel "
                "and contact a healthcare professional if needed."
            )

        else:

            st.success(
                "No listed symptoms selected. "
                "This does not guarantee that there is no health problem."
            )

        st.caption(
            "This is a rule-based educational assessment, "
            "not a clinically validated AI prediction."
        )

# --------------------------------
# HEALTHCARE CHATBOT
# --------------------------------

elif page == "Healthcare Chatbot":

    st.header("🤖 Healthcare Chatbot")

    st.write("Ask a basic health-related question.")

    question = st.text_input(
        "Enter your question",
        placeholder="Example: What is fever?"
    )

    if st.button("Send Message"):

        if question.strip() == "":
            st.warning("Please enter a question.")

        else:

            q = question.lower()

            if "fever" in q or "temperature" in q:

                answer = """
                Fever means the body temperature is higher
                than normal. It can occur due to infections
                and other conditions.

                Rest and drink fluids if you can.
                Seek medical advice when symptoms are severe,
                persistent or concerning.
                """

            elif "cough" in q:

                answer = """
                Cough is a protective response that helps
                clear the airways.

                Drink fluids and avoid smoke or other irritants.
                Contact a healthcare professional if it is
                severe, persistent or associated with breathing problems.
                """

            elif "headache" in q:

                answer = """
                Headaches can have many causes, including
                dehydration, stress and illness.

                Rest and drink water.
                Seek medical help for sudden severe headaches
                or headaches with concerning symptoms.
                """

            elif "water" in q or "hydration" in q:

                answer = """
                Drinking enough water helps the body function
                normally. Fluid needs vary with activity,
                weather and health conditions.
                """

            elif "exercise" in q:

                answer = """
                Regular physical activity supports general health.
                Choose safe activities suitable for your age
                and health condition.
                """

            elif "sleep" in q:

                answer = """
                Adequate sleep supports physical and mental health.
                Maintaining a regular sleep schedule can help.
                """

            elif "emergency" in q or "breathing" in q:

                answer = """
                Severe difficulty breathing is an emergency.
                Contact local emergency services immediately.
                In India, call 112 for emergency assistance.
                """

            else:

                answer = """
                I can provide general information about fever,
                cough, headaches, hydration, exercise and sleep.

                For personal medical concerns, please consult
                a qualified healthcare professional.
                """

            st.chat_message("user").write(question)

            st.chat_message("assistant").write(answer)

    st.info(
        "The chatbot uses predefined educational responses. "
        "It is not a medical diagnosis tool."
    )

# --------------------------------
# DASHBOARD
# --------------------------------

elif page == "Dashboard":

    st.header("📈 Healthcare Dashboard")

    st.write("Project overview")

    col1, col2, col3 = st.columns(3)

    with col1:
        st.metric("Main Modules", "4")

    with col2:
        st.metric("Application", "Streamlit")

    with col3:
        st.metric("Prediction Type", "Rule-based")

    st.markdown("---")

    st.subheader("Available Features")

    st.write("""
    1. Health Monitoring
    2. Basic Risk Assessment
    3. Healthcare Chatbot
    4. Project Dashboard
    """)

    st.subheader("System Information")

    st.write("Application: AI-Based Healthcare Assistance")
    st.write("Programming Language: Python")
    st.write("Frontend: Streamlit")
    st.write("Assessment: Rule-based logic")

# --------------------------------
# ABOUT PROJECT
# --------------------------------

elif page == "About Project":

    st.header("About the Project")

    st.write("""
    Project Name:
    AI-Based Healthcare Assistance and Risk Prediction

    Technologies Used:
    - Python
    - Streamlit

    Project Modules:
    - Health Monitoring
    - Risk Assessment
    - Healthcare Chatbot
    - Dashboard

    Project Objective:

    To create a simple healthcare assistance application
    that demonstrates how Python can be used to present
    health information and basic safety assessments.
    """)

    st.warning("""
    Limitations:
    - Not a real medical diagnosis system.
    - Does not replace doctors.
    - Does not use clinically trained machine learning.
    - Results may not reflect a person's actual health condition.
    """)

    st.success("Thank you for using AI Healthcare Assistance!")

# --------------------------------
# FOOTER
# --------------------------------

st.markdown("---")

st.caption(
    "AI-Based Healthcare Assistance | "
    "Python + Streamlit | Educational Project"
) 
