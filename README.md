# Siddharth Sharma - Portfolio Backend Setup

This portfolio is built using pure HTML, CSS, and JS (no framework bloat required). However, to make the Contact Form functional and send emails directly to `siddharthsharma1802@gmail.com`, you must connect it to an email service. 

Since this is a static website, the easiest and most professional method is using **EmailJS**.

## Option 1: Integrating EmailJS (Highly Recommended)

Using EmailJS allows you to send emails directly from the frontend without needing to host a Node.js server.

### Step 1: Account Setup
1. Go to [EmailJS](https://www.emailjs.com/) and create a free account.
2. Under **Email Services**, click **Add New Service** and connect your Gmail account (`siddharthsharma1802@gmail.com`). 
3. Note down your `Service ID`.

### Step 2: Create Email Template
1. Go to **Email Templates** and create a new template.
2. Structure it like so:
   - **To Email:** `siddharthsharma1802@gmail.com`
   - **Subject:** New Contact Form Submission from {{name}}
   - **Content:**
     ```
     You got a new message!
     Name: {{name}}
     Email: {{email}}
     Message: {{message}}
     ```
3. Save the template and note down the `Template ID`.

### Step 3: Implement in JavaScript
1. Go to **Account > API Keys** and note your `Public Key`.
2. Open `js/main.js` and locate the `Contact Form Logic` block.
3. Use the following code template:

```javascript
// Add this inside the submit event listener where the TODO is located
emailjs.init("YOUR_PUBLIC_KEY");

emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", {
    name: name,
    email: email,
    message: message,
}).then(function(response) {
    console.log('SUCCESS!', response.status, response.text);
    // show success message
}, function(error) {
    console.log('FAILED...', error);
    // show error message
});
```

---

## Option 2: Using Node.js (Alternative)
If you prefer rolling your own backend using Node.js/Express, the flow requires:
1. Initialize a generic Express server.
2. Install `nodemailer` in the Node environment.
3. Serve a `POST /contact` endpoint that accepts `{ name, email, message }`.
4. Fetch from `js/main.js` to that backend endpoint using `fetch()`.

*Due to server deployment overhead, Option 1 (EmailJS) is strongly recommended for this setup.*

---

## Final Customization Checklist
Before sending this link to others:
- [ ] Replace `href="#"` for LinkedIn with your actual LinkedIn URL in `index.html`.
- [ ] Replace the literal `<i>` icons in `.image-placeholder` elements with actual `<img src="path/to/img.jpg">` tags to upload your real photos.
- [ ] Optionally switch out Boxicons (currently used) to any specific custom SVG packages if desired down the line.
