import streamlit as st

st.title("💊 Drug Manufacturing Simulator")

# INPUT
force = st.slider("Compression Force (kN)", 5, 30, 10)

# PROCESS MODEL (pharma logic)
hardness = 0.5 * force - 0.01 * force**2
friability = max(0, 100 - 2.5 * hardness)
disintegration = 2 + 0.3 * hardness
dissolution = max(1, 10 - 0.2 * hardness)

# OUTPUT
st.subheader("Tablet Quality Results")

st.write("Hardness:", round(hardness, 2))
st.write("Friability (% loss):", round(friability, 2))
st.write("Disintegration time (min):", round(disintegration, 2))
st.write("Dissolution time (min):", round(dissolution, 2))

st.line_chart({
    "Hardness": [hardness],
    "Friability": [friability],
    "Disintegration": [disintegration]
})
