# Remove Checkmark from Unverified Status Implementation Design

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remove the checkmark (✓) from the "未认证" status display while keeping the text in gray color. The "已认证" status will continue to show the green checkmark as before.

**Architecture:** Modify the JavaScript functions that generate the verification status HTML to conditionally include or exclude the checkmark based on the qualificationStatus value. Use direct HTML generation instead of CSS-based checkmark display.

**Tech Stack:** HTML, CSS, JavaScript (Vanilla)

## Global Constraints

- Maintain existing functionality for approved status (green checkmark)
- Keep text color coding (green for approved, gray for unapproved)
- Preserve existing CSS classes where possible
- Ensure accessibility is maintained
- Make minimal changes to existing code structure

---

## Design Overview

### Current Implementation
- **已认证 (APPROVED)**: `<span class="status-item" style="color: #4caf50;">✓ 已认证</span>`
- **未认证 (other)**: `<span class="status-item" style="color: #999;">✓ 未认证</span>`

### Modified Implementation
- **已认证 (APPROVED)**: `<span class="status-item" style="color: #4caf50;">✓ 已认证</span>` (unchanged)
- **未认证 (other)**: `<span style="color: #999;">未认证</span>` (no checkmark, no class)

### Files to Modify
1. `boiler-server/src/main/resources/static/userDetail.html` - Main file containing both HTML structure and JavaScript

### Functions to Modify
1. `updateSellerSpecificFields()` - Lines 1085-1093
2. `updateBuyerProfile()` - Lines 1114-1117

### CSS Considerations
- The `.status-item::before` CSS rule (lines 182-186) will only apply to approved states
- No additional CSS changes needed
- Existing styling for approved status remains unchanged

## Implementation Details

### JavaScript Logic Changes

#### updateSellerSpecificFields() Function
```javascript
// Current code (lines 1088-1092):
if (data.qualificationStatus === 'APPROVED') {
    verificationStatus.innerHTML = '<span class="status-item" style="color: #4caf50;">✓ 已认证</span>';
} else {
    verificationStatus.innerHTML = '<span class="status-item" style="color: #999;">未认证</span>';
}

// Modified code:
if (data.qualificationStatus === 'APPROVED') {
    verificationStatus.innerHTML = '<span class="status-item" style="color: #4caf50;">✓ 已认证</span>';
} else {
    verificationStatus.innerHTML = '<span style="color: #999;">未认证</span>';
}
```

#### updateBuyerProfile() Function
```javascript
// Current code (lines 1115-1116):
verificationStatus.innerHTML = '<span class="status-item" style="color: #999;">未认证</span>';

// Modified code:
verificationStatus.innerHTML = '<span style="color: #999;">未认证</span>';
```

### Key Benefits
1. **Semantic clarity**: JavaScript directly controls what content is displayed
2. **Maintainability**: Easy to modify display logic in one place
3. **Performance**: No CSS pseudo-elements needed for unverified state
4. **Consistency**: Same approach used for both seller and buyer verification status

### Testing Strategy
1. Verify approved status still shows green checkmark
2. Verify unapproved status shows gray text without checkmark
3. Test both seller and buyer profile views
4. Ensure no layout changes occur
5. Verify accessibility is maintained

## Risk Assessment
- **Low risk**: Changes are localized and don't affect other functionality
- **Backward compatible**: Existing approved status behavior unchanged
- **Minimal scope**: Only affects two small functions in one file

---

## Implementation Plan

### Task 1: Modify updateSellerSpecificFields Function
**Files:**
- Modify: `boiler-server/src/main/resources/static/userDetail.html:1088-1092`

**Interfaces:**
- Consumes: `data.qualificationStatus` from API response
- Produces: HTML string for verification status display

- [ ] **Step 1: Locate the target function**
   - Open `userDetail.html` and navigate to `updateSellerSpecificFields` function
   - Identify the verification status HTML generation code (lines 1088-1092)

- [ ] **Step 2: Modify the else clause**
   - Change line 1091 from:
     ```javascript
     verificationStatus.innerHTML = '<span class="status-item" style="color: #999;">未认证</span>';
     ```
   - To:
     ```javascript
     verificationStatus.innerHTML = '<span style="color: #999;">未认证</span>';
     ```

- [ ] **Step 3: Test the change**
   - Reload the page in browser
   - Verify unverified sellers show "未认证" without checkmark
   - Verify verified sellers still show "✓ 已认证" with checkmark

- [ ] **Step 4: Commit the change**
   ```bash
   git add boiler-server/src/main/resources/static/userDetail.html
   git commit -m "feat: remove checkmark from unverified seller status"
   ```

### Task 2: Modify updateBuyerProfile Function
**Files:**
- Modify: `boiler-server/src/main/resources/static/userDetail.html:1115-1116`

**Interfaces:**
- Consumes: Buyer profile data
- Produces: HTML string for buyer verification status

- [ ] **Step 1: Locate the target function**
   - Open `userDetail.html` and navigate to `updateBuyerProfile` function
   - Identify the verification status HTML generation code (lines 1115-1116)

- [ ] **Step 2: Modify the verification status line**
   - Change line 1116 from:
     ```javascript
     verificationStatus.innerHTML = '<span class="status-item" style="color: #999;">未认证</span>';
     ```
   - To:
     ```javascript
     verificationStatus.innerHTML = '<span style="color: #999;">未认证</span>';
     ```

- [ ] **Step 3: Test the change**
   - Reload the page in browser
   - Switch to buyer profile view
   - Verify unverified buyers show "未认证" without checkmark

- [ ] **Step 4: Commit the change**
   ```bash
   git add boiler-server/src/main/resources/static/userDetail.html
   git commit -m "feat: remove checkmark from unverified buyer status"
   ```

### Task 3: Verify Overall Functionality
**Files:**
- Test: `boiler-server/src/main/resources/static/userDetail.html`

- [ ] **Step 1: Test seller scenarios**
   - Create test case for approved seller
   - Create test case for unapproved seller
   - Verify both display correctly

- [ ] **Step 2: Test buyer scenarios**
   - Create test case for buyer profile
   - Verify unverified status displays correctly

- [ ] **Step 3: Cross-browser testing**
   - Test in Chrome, Firefox, Edge
   - Ensure consistent behavior across browsers

- [ ] **Step 4: Final commit**
   ```bash
   git add boiler-server/src/main/resources/static/userDetail.html
   git commit -m "feat: complete verification status checkmark removal"
   ```

---

## Success Criteria

1. ✅ **Approved status**: Shows "✓ 已认证" in green with checkmark
2. ✅ **Unapproved status**: Shows "未认证" in gray without checkmark
3. ✅ **Seller view**: Correctly displays for both user types
4. ✅ **Buyer view**: Correctly displays for buyer profiles
5. ✅ **No layout changes**: Page layout remains unchanged
6. ✅ **Accessibility**: Screen readers can still read the status correctly