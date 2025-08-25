# oddball-code-challenge-repo-1756143901082-sampson-full-stack

# Coding Challenge

## Problem Description
Hello Bryce! Welcome to your coding challenge for the Full Stack Engineer position at Wilcore. In this challenge, you will be developing a simple form application that allows users to submit their information. The application will consist of a front-end built with React and a back-end API built with Ruby on Rails. Your task is to create reusable components that adhere to the VA Design System, manage dynamic schema-based forms, and implement secure APIs for form submission.

You will be given starter code files that contain some intentional bugs. Your goal is to identify and fix these bugs while implementing the required features.

## Requirements
1. **Front-End**: 
   - Create a React component for the form that takes user input (name, email, and message).
   - Implement data validation for the form fields (e.g., required fields, valid email format).
   - Ensure the form follows accessibility best practices (WCAG, Section 508).
   - Use JSON Schema for dynamic form generation.
  
2. **Back-End**: 
   - Create a Rails API that accepts POST requests to save the submitted form data.
   - Ensure the API validates the incoming data and returns appropriate error messages.
   - Implement proper security measures for the API (e.g., authentication, rate limiting).

3. **Testing**: 
   - Write automated tests for both the front-end and back-end components.
   - Ensure that all tests pass successfully before submission.

## Technical Specifications
- **Front-End**: React, JavaScript, JSON Schema Form libraries
- **Back-End**: Ruby on Rails, REST API
- **Database**: Use SQLite for local development
- **Version Control**: Use Git for version control, and commit your changes frequently.
- **Deployment**: Use a cloud platform (AWS preferred) for deployment. 

## Evaluation Criteria
- Code Quality: Clean, maintainable, and well-organized code.
- Functionality: All features work as expected, and the application meets the requirements.
- Testing: Adequate test coverage and successful test execution.
- Accessibility: Compliance with accessibility standards.
- Bug Fixing: Successful identification and resolution of bugs in the starter code.

## Submission Instructions
1. Clone the provided starter code repository from GitHub.
2. Complete the coding challenge based on the requirements above.
3. Test your application thoroughly to ensure all features are working correctly.
4. Push your changes to your GitHub repository.
5. Submit the link to your GitHub repository to the hiring team.

### Starter Code Files
Below are the starter code files that you will be working with. Please note that they contain bugs that you will need to identify and fix:

**`frontend/src/Form.js`**
```javascript
import React, { useState } from 'react';

const Form = () => {
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [message, setMessage] = useState('');
    
    const handleSubmit = (event) => {
        event.preventDefault();
        // Submit form data to the API
        fetch('/api/submit', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({ name, email, message }),
        })
        .then(response => response.json())
        .then(data => {
            console.log('Success:', data);
        })
        .catch(error => {
            console.error('Error:', error);
        });
    };

    return (
        <form onSubmit={handleSubmit}>
            <label>
                Name:
                <input type="text" value={name} onChange={(e) => setName(e.target.value)} required />
            </label>
            <label>
                Email:
                <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} required />
            </label>
            <label>
                Message:
                <textarea value={message} onChange={(e) => setMessage(e.target.value)} required />
            </label>
            <button type="submit">Submit</button>
        </form>
    );
};

export default Form;
```

**`backend/app/controllers/form_controller.rb`**
```ruby
class FormController < ApplicationController
  def submit
    form_data = params.require(:form).permit(:name, :email, :message)
    
    # Here you would typically save the data to the database
    if form_data[:name].blank? || form_data[:email].blank? || form_data[:message].blank?
      render json: { error: 'All fields are required.' }, status: :unprocessable_entity
    else
      render json: { message: 'Form submitted successfully!' }, status: :ok
    end
  end
end
```

**`backend/config/routes.rb`**
```ruby
Rails.application.routes.draw do
  post '/api/submit', to: 'form#submit'
end
```

Good luck, Bryce! We look forward to seeing your solution.