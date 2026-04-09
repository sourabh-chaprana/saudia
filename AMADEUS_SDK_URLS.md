# Amadeus SDK URL Configuration Guide

## Current Issue
The SDK URLs are returning 404 errors and CORS policy blocks. This means the URLs are incorrect or the SDK needs to be loaded differently.

## Possible Solutions

### 1. Check Amadeus Documentation
Contact Amadeus support or check their official documentation for the correct SDK URLs. The URLs might be:
- Different domain structure
- Different version format
- Require authentication/tokens
- Only available in specific environments

### 2. Common URL Patterns to Try

**UAT/Testing Environment:**
```html
<!-- Option 1: UAT checkout domain -->
<link href="https://checkout-uat.payment.amadeus.com/checkout/sdk/V5.1.0/sdk.css" />
<script src="https://checkout-uat.payment.amadeus.com/checkout/sdk/V5.1.0/sdk-es2015.js"></script>

<!-- Option 2: UAT API domain -->
<link href="https://api-uat.payment.amadeus.com/checkout/sdk/V5.1.0/sdk.css" />
<script src="https://api-uat.payment.amadeus.com/checkout/sdk/V5.1.0/sdk-es2015.js"></script>
```

**Production Environment:**
```html
<!-- Option 1: Production checkout domain -->
<link href="https://checkout.payment.amadeus.com/checkout/sdk/V5.1.0/sdk.css" />
<script src="https://checkout.payment.amadeus.com/checkout/sdk/V5.1.0/sdk-es2015.js"></script>

<!-- Option 2: Production API domain -->
<link href="https://api.payment.amadeus.com/checkout/sdk/V5.1.0/sdk.css" />
<script src="https://api.payment.amadeus.com/checkout/sdk/V5.1.0/sdk-es2015.js"></script>
```

### 3. Version Numbers
Try different version formats:
- `V5.1.0` (current)
- `5.1.0` (without V prefix)
- `v5.1.0` (lowercase v)
- `V5.0.0` (previous version)
- Latest version from Amadeus docs

### 4. Alternative: Dynamic Loading
If static URLs don't work, you can load the SDK dynamically from your backend or a CDN proxy:

```javascript
// In PaymentPage.jsx useEffect
const loadSDK = async () => {
  try {
    // Load CSS
    const link = document.createElement('link');
    link.rel = 'stylesheet';
    link.href = 'SDK_CSS_URL_HERE';
    document.head.appendChild(link);

    // Load JS
    const script = document.createElement('script');
    script.src = 'SDK_JS_URL_HERE';
    script.onload = () => {
      // SDK loaded, initialize
      initializeAmadeusCheckout();
    };
    script.onerror = () => {
      setSdkError('Failed to load SDK');
    };
    document.body.appendChild(script);
  } catch (error) {
    console.error('SDK loading error:', error);
  }
};
```

### 5. Contact Amadeus Support
Since these are proprietary URLs, you need to:
1. Contact your Amadeus account manager
2. Request the correct SDK URLs for your integration
3. Ask for:
   - Correct domain names
   - Version numbers
   - Any authentication requirements
   - CORS configuration if needed

### 6. Check Network Tab
1. Open browser DevTools → Network tab
2. Refresh the page
3. Look for failed requests to Amadeus domains
4. Check if URLs redirect or return different errors
5. Note any redirect URLs that might be correct

## Temporary Workaround
Until you get the correct URLs, you can:
1. Comment out the SDK script tags in `index.html`
2. Mock the payment flow for development
3. Add a placeholder payment form
4. Implement the real SDK once URLs are confirmed

## Files to Update
1. `saudiaAionos/index.html` - Update script and link tags with correct URLs
2. `saudiaAionos/src/pages/PaymentPage.jsx` - Update environment config if needed

## Verification
After updating URLs, check:
- Browser console for errors
- Network tab for successful SDK loads
- `window.AmadeusCheckout` should be available globally

