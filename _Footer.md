<!-- Add this footer to your main HTML file -->
<footer>
  <div class="footer-content">
    <p>© 2025 Your Company Name. All rights reserved.</p>
  </div>
</footer>

// components/Footer.js
import React from 'react';

const Footer = () => {
  return (
    <footer style={footerStyle}>
      <p>&copy; {new Date().getFullYear()} Pay-with-Pi. All rights reserved.</p>
      <p>Custom Footer Content Here</p>
    </footer>
  );
};

const footerStyle = {
  backgroundColor: '#f8f9fa',
  textAlign: 'center',
  padding: '1rem 0',
  position: 'fixed',
  left: 0,
  bottom: 0,
  width: '100%'
};

export default Footer;

/* src/components/Footer.css */

footer {
  background-color: #f8f9fa;
  padding: 20px;
  text-align: center;
  border-top: 1px solid #e7e7e7;
}

footer p {
  margin: 0;
  color: #6c757d;
}
document.addEventListener('DOMContentLoaded', function() {
  const privacyLink = document.querySelector('footer .footer-content a[href="privacy.html"]');
  if (privacyLink) {
    privacyLink.addEventListener('click', function(event) {
      event.preventDefault();
      // Add your custom JavaScript logic here
      alert('Privacy policy link clicked!');
    });
  }
});