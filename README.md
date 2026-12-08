# Ex06 BMI Calculator
## Date: 08/12/2026

## AIM
To develop a responsive and interactive Body Mass Index (BMI) Calculator using React that allows users to input their height and weight, and calculates their BMI to categorize their health status (e.g., Underweight, Normal, Overweight, Obese).

## DESIGN STEPS

### STEP 1: Initialize React Project

<li>Create a new React app using create-react-app.</li>
<li>Install React Router using:</li>
npm install react-router-dom

### STEP 2: Set Up Routing

Create routing structure with react-router-dom:

<li>Home route (/) – Intro or Navigation</li>

<li>BMI Calculator route (/bmi)</li>

<li>Result route (/result)</li>

### STEP 3: Design the BMI Form Page

<li>Create a form to accept Height (in cm or m) and Weight (in kg).</li>

<li>On form submit, navigate to the result page with entered values via URL query params or context/state.</li>

## STEP 4: Handle Input Validation

<li>Check if height and weight are valid numbers.</li>

<li>Optionally, show error messages for invalid inputs.</li>

### STEP 5: Perform BMI Calculation

<li>In the result component:

<li>Extract height and weight from the route (URL or passed state).</li>

<li>Apply the BMI formula:</li>

![image](https://github.com/user-attachments/assets/ec785506-c96b-489e-8783-fb1a5d36101a)
​
 
<li>Convert height from cm to m if needed.</li></li>

### STEP 6: Display Result

<li>Show calculated BMI.</li>

<li>Show category based on BMI range:

<li>Underweight, Normal, Overweight, Obese, etc.</li></li>

### STEP 7: Navigation Options

<li>Provide a button to go back to the BMI form to calculate again.</li>

### STEP 8: Enhancements

<li>Add styling using CSS or Tailwind.</li>

## PROGRAM

Home.js
```

import React from 'react';
import { Link } from 'react-router-dom';

function Home() {
  return (
    <div className="home-container">

      <nav className="navbar">
        <h2>BMI Calculator</h2>
        <Link to="/bmi" className="nav-link">
          Get Started
        </Link>
      </nav>

      <div className="hero">

        <div className="hero-content">

          <p className="tagline">
            YOUR HEALTH, YOUR PRIORITY
          </p>

          <h1>
            Know Your Body.
            <span> Understand Your Health.</span>
          </h1>

          <p className="description">
            Calculate your Body Mass Index easily.
            Enter your height and weight to understand
            your BMI category and take a step towards
            a healthier lifestyle.
          </p>

          <Link to="/bmi" className="primary-btn">
            Calculate Your BMI →
          </Link>

        </div>

        <div className="hero-card">
          <div className="health-icon">♥</div>
          <h2>Healthy Living</h2>
          <p>
            Small steps today, healthier tomorrow.
          </p>
        </div>

      </div>

      <footer>
        © 2026 BMI Calculator | Built with React
      </footer>

    </div>
  );
}

export default Home;
```
BMI.js
```

import React, { useState } from 'react';
import { Link, useNavigate } from 'react-router-dom';

function BMI() {

  const [height, setHeight] = useState('');
  const [weight, setWeight] = useState('');
  const [error, setError] = useState('');

  const navigate = useNavigate();

  const handleSubmit = (e) => {

    e.preventDefault();

    const h = Number(height);
    const w = Number(weight);

    if (
      height.trim() === '' ||
      weight.trim() === '' ||
      !Number.isFinite(h) ||
      !Number.isFinite(w)
    ) {
      setError('Please enter valid height and weight.');
      return;
    }

    if (h <= 0 || h > 300 || w <= 0 || w > 500) {
      setError('Please enter realistic height and weight values.');
      return;
    }

    navigate('/result', {
      state: {
        height: h,
        weight: w
      }
    });
  };

  return (
    <div className="page-container">

      <div className="calculator-card">

        <Link to="/" className="back-link">
          ← Home
        </Link>

        <h1>BMI Calculator</h1>

        <p className="subtitle">
          Enter your details to calculate your
          Body Mass Index.
        </p>

        <form onSubmit={handleSubmit}>

          <div className="input-group">

            <label htmlFor="height">
              Height (cm)
            </label>

            <input
              id="height"
              type="number"
              placeholder="Enter your height in cm"
              value={height}
              onChange={(e) => {
                setHeight(e.target.value);
                setError('');
              }}
              min="1"
              max="300"
              step="any"
              required
            />

          </div>

          <div className="input-group">

            <label htmlFor="weight">
              Weight (kg)
            </label>

            <input
              id="weight"
              type="number"
              placeholder="Enter your weight in kg"
              value={weight}
              onChange={(e) => {
                setWeight(e.target.value);
                setError('');
              }}
              min="1"
              max="500"
              step="any"
              required
            />

          </div>

          {error && (
            <p className="error-message">
              {error}
            </p>
          )}

          <button
            type="submit"
            className="primary-btn full-btn"
          >
            Calculate BMI
          </button>

        </form>

      </div>

    </div>
  );
}

export default BMI;
```
Result.js
```

import React from 'react';
import {
  Link,
  useLocation,
  Navigate
} from 'react-router-dom';

function Result() {

  const location = useLocation();
  const data = location.state;

  if (
    !data ||
    !Number.isFinite(data.height) ||
    !Number.isFinite(data.weight) ||
    data.height <= 0 ||
    data.weight <= 0
  ) {
    return <Navigate to="/bmi" replace />;
  }

  const { height, weight } = data;

  const heightInMeters = height / 100;

  const bmi =
    weight / (heightInMeters * heightInMeters);

  const bmiValue = bmi.toFixed(1);

  let category = '';
  let message = '';

  if (bmi < 18.5) {

    category = 'Underweight';
    message = 'Your BMI is below the normal range.';

  } else if (bmi < 25) {

    category = 'Normal Weight';
    message = 'Your BMI is within the normal range.';

  } else if (bmi < 30) {

    category = 'Overweight';
    message = 'Your BMI is above the normal range.';

  } else {

    category = 'Obese';
    message = 'Your BMI is in the obesity range.';

  }

  return (
    <div className="page-container">

      <div className="result-card">

        <p className="tagline">
          YOUR BMI RESULT
        </p>

        <h1>Calculation Complete!</h1>

        <div className="bmi-circle">

          <span>Your BMI</span>

          <h2>{bmiValue}</h2>

        </div>

        <h2 className="category">
          {category}
        </h2>

        <p className="result-message">
          {message}
        </p>

        <div className="result-details">

          <p>
            Height:
            <strong>{height} cm</strong>
          </p>

          <p>
            Weight:
            <strong>{weight} kg</strong>
          </p>

        </div>

        <Link to="/bmi" className="primary-btn">
          Calculate Again
        </Link>

        <p className="disclaimer">
          BMI is a screening measure and not a medical diagnosis.
        </p>

      </div>

    </div>
  );
}

export default Result;
```


## OUTPUT
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)





## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.
