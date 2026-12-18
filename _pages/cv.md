---
layout: page
title: CV
permalink: /cv/
nav: true
nav_order: 6
description: Request a copy of my CV.
---

<link rel="stylesheet" href="{{ '/assets/css/academic.css' | relative_url }}">

My CV is available upon request. Please complete the form below, and I will get back to you by email.

<form class="cv-request-form"
      action="https://formspree.io/f/xbgyagvl"
      method="POST">

  <label for="name">Full name *</label>
  <input type="text" id="name" name="name"
         placeholder="Enter your full name"
         autocomplete="name" required>

  <label for="email">Email address *</label>
  <input type="email" id="email" name="email"
         placeholder="Enter your email address"
         autocomplete="email" required>

  <label for="institution">Institution / Organization</label>
  <input type="text" id="institution" name="institution"
         placeholder="Enter your institution or organization"
         autocomplete="organization">

  <label for="purpose">Purpose of request *</label>
  <textarea id="purpose" name="purpose" rows="5"
            placeholder="Please briefly describe your reason for requesting my CV."
            required></textarea>

  <input type="hidden" name="_subject"
         value="New CV Request">

  <p class="cv-privacy-note">
    Your information will be submitted through Formspree
    and used to respond to your CV request.
  </p>

  <button type="submit">Request CV</button>

</form>

<p id="cv-form-error" role="alert" hidden></p>

<div id="cv-confirmation" hidden tabindex="-1"
     style="max-width:620px; text-align:center;
     padding:3rem 1rem;">

  <div style="width:58px; height:58px;
              border:1px solid var(--academic-heading);
              border-radius:50%; margin:0 auto 1.5rem;
              display:grid; place-items:center;
              color:var(--academic-heading);
              font-size:30px;">
    &#10003;
  </div>

  <h2 style="border:none;">
    Thank you for your interest.
  </h2>

  <p>Your CV request has been received successfully.
     I appreciate your interest and will review
     your request personally.</p>

  <p><em>I look forward to connecting with you.</em></p>

  <hr>

  <p>
    <a href="/">Return to Homepage</a>
    &nbsp; · &nbsp;
    <a href="/research/">Explore My Research</a>
  </p>
</div>

<script>
(function () {
  const form = document.querySelector(".cv-request-form");
  const confirmation = document.getElementById("cv-confirmation");
  const error = document.getElementById("cv-form-error");
  const button = form.querySelector('button[type="submit"]');

  form.addEventListener("submit", async function (event) {
    event.preventDefault();

    if (!form.reportValidity()) return;

    button.disabled = true;
    button.textContent = "Sending request...";
    error.hidden = true;

    try {
      const response = await fetch(form.action, {
        method: "POST",
        body: new FormData(form),
        headers: { "Accept": "application/json" }
      });

      if (!response.ok) {
        throw new Error("Submission failed");
      }

      form.reset();
      form.hidden = true;
      confirmation.hidden = false;
      confirmation.focus();

    } catch (e) {
      error.textContent = "Unable to submit your request. Please try again.";
      error.hidden = false;
    } finally {
      button.disabled = false;
      button.textContent = "Request CV";
    }
  });
})();
</script>


<style>
.cv-request-form {
  max-width: 620px;
  margin: 1.5rem 0 2rem;
}

.cv-request-form label {
  display: block;
  margin: 1.15rem 0 0.4rem;
  font-weight: 600;
  color: var(--academic-heading);
}

.cv-request-form input:not([type="hidden"]),
.cv-request-form textarea {
  display: block;
  width: 100%;
  box-sizing: border-box;
  padding: 0.75rem;
  border: 1px solid var(--academic-rule);
  border-radius: 4px;
  background: var(--global-bg-color);
  color: var(--global-text-color);
  font: inherit;
}

.cv-request-form input::placeholder,
.cv-request-form textarea::placeholder {
  color: var(--academic-muted);
  opacity: 1;
}

.cv-request-form textarea {
  resize: vertical;
}

.cv-request-form button {
  background: var(--academic-heading);
  color: var(--global-bg-color);
  border: none;
  border-radius: 4px;
  padding: 0.65rem 1.4rem;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
}

.cv-request-form button:hover {
  background: var(--global-hover-color);
}

.cv-privacy-note {
  margin-top: 1rem;
  font-size: 0.85rem;
  color: var(--academic-muted);
}
</style>
