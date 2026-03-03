# 🔐 Admin Guide: Complete Site Management

Welcome to the PESU Connect Admin Panel! This guide covers all administrative features and capabilities for managing the PESU Connect platform.

---

## Table of Contents

1. [Admin Dashboard Overview](#admin-dashboard-overview)
2. [User Management](#user-management)
3. [Club Request Management](#club-request-management)
4. [Club Management](#club-management)
5. [Event Management](#event-management)
6. [Best Practices](#best-practices)
7. [Troubleshooting](#troubleshooting)

---

## Admin Dashboard Overview

### Accessing the Admin Dashboard

1. **Login to PESU Connect**
   - Use your pesu credentials
   - You will automatically have access to admin features

2. **Navigate to Dashboard**
   - Click on your profile/dashboard link
   - You'll see an "Admin Controls" section with quick access buttons

### Admin Dashboard Layout

The admin dashboard provides quick access to all management features:

```
┌─────────────────────────────────────┐
│    ADMIN CONTROLS                   │
├─────────────────────────────────────┤
│  • Manage Clubs                     │
│  • Manage Events                    │
│  • Manage Users                     │
│  • Approve Club Requests            │
│  • Manage Announcements             │
└─────────────────────────────────────┘
```

### Admin Tab in Dashboard

When logged in as admin, you'll see an "Admin Controls" tab in your dashboard navigation. This tab shows:

- **Admin-exclusive sections** for managing users, clubs, events, and content
- **Alert badges** showing pending club requests that need action
- **Quick action buttons** for common administrative tasks

---

## User Management

### Accessing User Management

1. **From Dashboard:**
   - Click "Admin Controls" tab
   - Click "Manage Users" button
   - Or navigate to `/dashboard/manage-users`

2. **What You Can Do:**
   - View all platform users
   - Search and filter users
   - Change user roles
   - Upload/delete user profile pictures
   - Force logout users(WIP)

### Viewing All Users

#### User List Display

The user management page shows:

- **User Name** - Full name of the user
- **SRN** - Student registration number
- **Email** - User's email address
- **Role** - Current role (Student or Admin)
- **Profile Picture** - User's avatar (if uploaded)
- **Actions** - Buttons to manage the user

#### Searching Users

**Find users by:**

1. **Name** - Type user's full name
2. **SRN** - Type student registration number
3. **Email** - Type email address

The search is **real-time** - results update as you type.

### Changing User Roles

#### Converting Student to Admin

1. **Locate the user** in the user list
2. **Click the role dropdown** next to the user
3. **Select "Admin"** from the dropdown options
4. **Confirm the change** by clicking the "Done" button
5. **Toast notification** will confirm success

#### Converting Admin to Student

1. **Locate the admin user** in the user list
2. **Click the role dropdown** next to the user
3. **Select "Student"** from the dropdown options
4. **Confirm the change** by clicking the "Done" button

⚠️ **Important Restrictions:**

- Only admins can change user roles
- Role changes take effect immediately

### Managing User Profile Pictures

#### Uploading a Profile Picture

Sometimes you may need to upload a profile picture on behalf of a user:

1. **Find the user** in the list
2. **Click the upload icon/button** for that user
3. **Select an image file** from your computer
4. **Image requirements:**
   - Format: PNG, JPG, WebP
   - Size: Less than 5MB
   - Recommended: 500x500px or larger

5. **Image is automatically:**
   - Compressed and optimized
   - Uploaded to cloud storage
   - Associated with the user account

6. **Success notification** confirms upload

#### Deleting a Profile Picture

1. **Find the user** with the profile picture
2. **Click the Remove Pic button** for that user's picture
3. **Confirm deletion**
4. **User's profile picture is removed** across the platform

### Force Logout Users

WIP

### User Management Best Practices

✅ **Do:**

- Review role assignments regularly
- Keep admin list small and trusted
- Document role changes
- Verify user identity before role changes
- Check user email before changes
- Use search to verify correct user
- Monitor for dormant accounts

❌ **Don't:**

- Grant admin role carelessly
- Promote users without verification
- Delete profile pics without asking user
- Force logout unnecessarily
- Change multiple users' roles without confirmation
- Leave test/dummy accounts active

---

## Club Request Management

### Understanding Club Requests

**Club Creation Workflow:**

1. Club leader submits club creation request
2. Request appears in **Pending Club Requests** section
3. Admin reviews request
4. Admin approves or rejects request
5. Club leader receives notification

### Accessing Club Requests

1. **From Dashboard:**
   - Click "Admin Controls" tab
   - Look for "Pending Club Requests" section
   - Section shows count of pending requests

2. **Or navigate directly** to clubs page and view pending requests

### Viewing Club Requests

#### Request Information Displayed

For each pending club request, you see:

- **Club Name** _(Required)_ - Official club name being requested
- **Short Description** - 1-2 sentence summary
- **Founded Date** - Historical founding date
- **Requested By** - User name and SRN
- **Request Date** - When the request was submitted
- **Request Status** - Current status (Pending, Approved, Rejected)

#### Expandable Request Details

Click a request to view full details:

- **Instagram link** if included
- **Staff Coordinator name** and department
- **Banner image** preview
- **Request submission timestamp**
- **Admin remarks** (if already reviewed)

### Approving Club Requests

#### Steps to Approve

1. **Click on the club request** to view details
2. **Review all information:**
   - Club name and description
   - Staff coordinator details
   - Founded date validity
   - Instagram and links

3. **Click "Approve" button**
4. **(Optional) Add a remark** (appears to club leader)
5. **Confirm approval**

#### What Happens After Approval

✅ **Immediately:**

- Request status changes to "Approved"
- Club is created in the system
- Club leader receives notification

✅ **Club leader can now:**

- Edit club details
- Add domains and ranks
- Add team members
- Create events

### Rejecting Club Requests

#### Steps to Reject

1. **Click on the club request** to view details
2. **Review information** for rejection reason
3. **Click "Reject" button**
4. **Provide a rejection reason/remark:**
   - Explain why the request was rejected
   - Give guidance for resubmission
   - Be professional and constructive

5. **Confirm rejection**

#### What Happens After Rejection

❌ **Immediately:**

- Request status changes to "Rejected"
- Remark is sent to club leader
- Club is NOT created

✅ **Club leader can:**

- Read rejection reason in dashboard
- Fix issues mentioned in remark
- Resubmit a new club request

#### Common Rejection Reasons

- ❌ Club already exists on platform
- ❌ Missing required information (staff coordinator)
- ❌ Invalid club name (contains inappropriate content)
- ❌ Founded date is in the future
- ❌ Duplicate request from same user
- ❌ Club violates platform policies
- ❌ Insufficient description detail

### Club Request Status Tracking

#### Status Meanings

| Status        | Meaning                   | Action Needed                 |
| ------------- | ------------------------- | ----------------------------- |
| **Pending**   | Awaiting admin review     | Review and approve/reject     |
| **Approved**  | Club created successfully | None - forward to club leader |
| **Rejected**  | Admin declined creation   | Club leader can resubmit      |
| **Completed** | (Alternate status)        | None - request handled        |

### Bulk Club Request Management

**Filtering Requests:**

- **View by Status:** Show pending, approved, or all requests
- **Sort by Date:** Newest or oldest first
- **Search:** Find clubs by name

### Club Request Best Practices

✅ **Do:**

- Review requests within 24 hours
- Provide clear rejection reasons
- Check for duplicate clubs before approving
- Verify staff coordinator information
- Ensure club names are appropriate
- Keep request history for records
- Communicate approval notifications

❌ **Don't:**

- Approve without verifying details
- Reject without clear reasoning
- Ignore pending requests for weeks
- Approve duplicate clubs
- Approve clubs with inappropriate names
- Forget to notify club leaders of decisions

---

## Club Management

### Direct Club Creation (Admin Only)

Admins can create clubs directly **without going through the request approval process**.

#### When to Use Direct Creation

- Setting up official university clubs
- Creating verified organizations
- Establishing administrative clubs
- Transferring clubs from legacy systems

#### How to Create a Club Directly

1. **Navigate to Clubs page**
2. **Click "Create New Club"**
3. **Select "Create Directly" (if admin)** - appears as an option for admins
4. **Fill in all club information:**
   - **Club Name** _(Required)_
   - **Short Description**
   - **Full Description** (rich text editor)
   - **Founded Date** _(Required)_
   - **Banner Image** (upload)
   - **Instagram URL**
   - **Staff Coordinator Name** _(Required for admin)_
   - **Staff Coordinator Department** _(Required for admin)_

5. **Instance Create** or **Submit for Self** - Choose action
6. **Club is immediately created** (no approval needed)
7. **You can immediately add:**
   - Ranks and leadership
   - Domains and sub-teams
   - Team members

### Managing All Clubs

#### Access Club Management

1. **From Dashboard:** Click "Admin Controls" → "Manage Clubs"
2. **Or navigate** to `/clubs`

#### Admin Club Features

Admins can:

- **View all clubs** on the platform
- **Edit any club** - change name, description, banner, etc.
- **Manage all rankings** - add/remove/reorder roles
- **Create domains** - add sub-teams
- **Manage members** - add/remove from any rank
- **Delete clubs** - remove from platform
- **View detailed club info** - all ranks, domains, members

#### Editing any Club

1. **Go to the club page**
2. **Click "Edit Club" button** (admins always see this)
3. **Modify any field:**
   - Basic info (name, description, dates)
   - Images (banner, logo)
   - Links (Instagram, etc.)
   - Team structure (ranks, domains)
   - Staff information

4. **Save Changes** - Immediately applied

### Viewing Club Details

#### Club Page Information

When viewing any club (as admin), you see:

- **Club banner and name**
- **Full description with formatting**
- **Recruitment status** (if enabled)
- **Team structure** with all ranks
- **All domains** with their members
- **Staff coordinator** information
- **Social links** (Instagram)
- **Founded date and club age**

#### Admin-Only Indicators

When viewing as admin:

- ✅ "Edit Club" button always visible

### Club Management Best Practices

✅ **Do:**

- Review club information periodically
- Verify staff coordinator assignments
- Keep club listings current and accurate
- Remove graduated leaders
- Archive inactive clubs
- Update club banners and media regularly
- Maintain accurate founded dates

❌ **Don't:**

- Delete active clubs without warning
- Change leadership without notification
- Create duplicate clubs
- Leave placeholder club names
- Ignore outdated information

---

## Event Management

### Creating Events

Both admins and club leaders can create events directly **without any approval process**. Events are immediately published and visible to all users.

#### How to Create an Event

1. **Navigate to Events page**
2. **Click "Create New Event"**
3. **Fill in all event information:**
   - **Event Name** _(Required)_
   - **Event Description** _(Required)_
   - **Start Date & Time** _(Required)_
   - **End Date & Time** _(Required)_
   - **Location** _(Required)_
   - **Event Banner** (optional, upload)
   - **Categories** (Workshop, Seminar, Hackathon, etc.)
   - **Tags** (for discoverability)
   - **Involved Clubs & Domains**
   - **Registration Details** (optional)

4. **Click "Create Event"**
5. **Event is immediately published** and visible to all users
6. **Event appears:**
   - Immediately on events page
   - In search results
   - On involved clubs' pages
   - In calendar views

### Managing All Events

#### Access Event Management

1. **From Dashboard:** Click "Admin Controls" → "Manage Events"
2. **Or navigate** to `/events`

#### Admin Event Features

Admins additionally can:

- **View all events** - All events on platform
- **Edit any event** - Change details, dates, location for any event
- **Delete events** - Remove any event from platform
- **Manage event details** - Edit everything for any event
- **View registrations** (if you have that feature)
- **Override event details** - Make changes that affect user experience

#### Editing Any Event

1. **Go to the event page**
2. **Click "Edit Event"** (admins always see this)
3. **Modify any information:**
   - Event name and description
   - Dates, times, and location
   - Banner and images
   - Categories and tags
   - Registration settings
   - Involved clubs/domains

4. **Save Changes** - Immediately applied
5. **Changes live instantly** (no re-approval)

### Viewing Event Details

#### What You Can See

As admin, when viewing any event:

- **Complete event information**
- **Full description** with formatting
- **All dates and times**
- **Location details**
- **Event banner and promotions**
- **Categories and tags**
- **Involved clubs and domains**
- **Registration details** if enabled
- **Approval status**

#### Admin-Only Features

- ✅ "Edit Event" button always visible for any event
- ✅ Can delete any event on platform
- ✅ Can extend event dates
- ✅ Can change event details anytime
- ✅ Can override any event settings

### Event Management Best Practices

✅ **Do:**

- Review events for accuracy
- Ensure dates are realistic and not in past
- Verify location information is complete
- Keep events current and updated
- Monitor for cancelled events
- Archive old events appropriately
- Verify no conflicting major events
- Ensure appropriate categorization

❌ **Don't:**

- Create events with past dates
- Leave incomplete event information
- Delete events without notification
- Create duplicate events
- Ignore cancelled events
- Leave events unpublished indefinitely
- Remove essential event details

---

## Site Content Management

### Managing Announcements

While not explicitly in requests, admins likely have special permissions for announcements.

#### Posting Announcements

1. **Navigate to Announcements section**
2. **Click "Post Announcement"** (admin feature)
3. **Enter announcement details:**
   - **Title** - Clear, concise subject
   - **Content** - Full announcement text
   - **Priority** - Urgent, Normal, Low
   - **Visibility** - Who should see this

4. **Click "Post"**
5. **Announcement appears** to all relevant users
6. **Users receive notifications** (if configured)

#### Editing/Deleting Announcements

- **Edit:** Click edit button, modify content, save
- **Delete:** Click delete button, confirm removal
- **Pin:** Mark important announcements to appear first

### Moderation Features

#### Reporting and Content Moderation

Admins should monitor for:

- ❌ Inappropriate club/event descriptions
- ❌ Offensive language in club names
- ❌ Fake or spam events
- ❌ Abusive user behavior
- ❌ Policy violations

#### Actions Available

- **Remove content** - Delete inappropriate clubs/events
- **Edit content** - Modify offensive elements
- **Warn users** - Notify of policy violations
- **Suspend accounts** - Temporarily restrict access (if configured)
- **Document issues** - Keep records for audit trail

---

## Best Practices

### General Administration

✅ **Platform Integrity:**

- Review all requests promptly (within 24 hours)
- Provide clear feedback on rejections
- Keep accurate admin records
- Monitor for duplicate content
- Verify information before approving
- Maintain consistent standards

✅ **User Management:**

- Keep admin list small and trusted
- Review role assignments quarterly
- Document significant changes
- Monitor for account misuse
- Respond to user issues promptly

✅ **Club Management:**

- Verify staff coordinator information
- Check for duplicate clubs
- Ensure unique club names
- Monitor for inactive clubs
- Keep club information current

✅ **Event Management:**

- Check date/time validity
- Ensure location clarity
- Prevent event overlaps
- Monitor for spam events
- Keep event history

### Communication

✅ **With Club Leaders:**

- Provide clear approval/rejection reasons
- Respond to inquiries promptly
- Notify of important policy changes
- Send approval confirmations
- Be constructive in feedback

✅ **With Users:**

- Explain role changes clearly
- Provide support documentation
- Respond to questions
- Maintain professional tone

### Security

✅ **Admin Account Protection:**

- Use strong passwords
- Keep admin list current
- Remove inactive admins
- Monitor admin activity
- Log important actions
- Regular security reviews

✅ **Data Handling:**

- Keep user information confidential
- Don't share private details
- Secure upload files
- Verify file types before upload
- Prevent unauthorized access

### Record Keeping

✅ **Maintain Records Of:**

- All club approvals/rejections
- User role changes
- Important admin actions
- Dates and times of actions
- Admins who performed actions
- Remarks and feedback provided

---

## Troubleshooting

### Common Admin Issues

#### Issue: Can't see Admin Controls

**Solution:**

- Verify your account is marked as "admin" role
- Try logging out and logging back in
- Check browser cache and refresh
- Try different browser

#### Issue: Approval/Rejection buttons not working

**Solution:**

- Ensure club request is still in "pending" status
- Refresh the page
- Check internet connection
- Try different browser
- Contact support if issue persists

#### Issue: Changes not saving

**Solution:**

- Check all required fields are filled
- Verify file sizes if uploading images
- Check internet connection
- Try refreshing the page
- Clear browser cache

#### Issue: Can't find a specific request

**Solution:**

- Use search function with club/event name
- Check status filters (pending, approved, rejected)
- Verify request hasn't already been handled
- Try different search terms
- Check date range if available

#### Issue: User role change failing

**Solution:**

- Can't demote yourself - ask another admin
- Verify user exists in system
- Check user email is valid
- Refresh page and try again
- Ensure you have admin privileges

#### Issue: Image upload failing

**Solution:**

- Check file size (must be under 5MB for profile pics)
- Verify file format (PNG, JPG, WebP)
- Check internet connection
- Try different image file
- Clear browser cache

### Need Support?

- 📧 Contact: pesuconnect@mail.com
- 📝 Document the issue with screenshots
- 🔍 Provide request/user IDs if applicable
- 📅 Include timestamp of issue
- 💬 Report bugs and feature requests

---

## Admin Permissions Summary

### What Admins Can Do

| Action                   | Permission                     |
| ------------------------ | ------------------------------ |
| View all users           | ✅ Yes                         |
| Change user roles        | ✅ Yes                         |
| Upload user profile pics | ✅ Yes                         |
| Delete user profile pics | ✅ Yes                         |
| Force logout users       | ✅ Yes                         |
| Create clubs directly    | ✅ Yes                         |
| Edit any club            | ✅ Yes                         |
| Delete clubs             | ✅ Yes                         |
| Manage club rankings     | ✅ Yes                         |
| Create domains           | ✅ Yes                         |
| Create events directly   | ✅ Yes                         |
| Edit any event           | ✅ Yes                         |
| Delete events            | ✅ Yes                         |
| Approve club requests    | ✅ Yes                         |
| Reject club requests     | ✅ Yes                         |
| Post announcements       | ✅ Yes                         |
| Manage site content      | ✅ Yes                         |
| Moderate content         | ✅ Yes (if configured)         |
| View admin logs          | ✅ Yes (if available)          |
| Manage other admins      | ⚠️ Limited (can't demote self) |

---

## Advanced Topics

### Bulk Operations

**Future Features** (if implemented):

- Bulk user role changes
- Batch club creation
- Mass event scheduling
- Automated reports
- Scheduled tasks

### Analytics & Reporting

**What to Monitor:**

- Total clubs on platform
- Total events created/month
- User growth metrics
- Administrator activity
- Content creation trends

### API Access for Admins

Admins have access to all APIs for:

- User data retrieval
- Club and event management
- Request processing
- Content administration
- Analytics queries

---

## Frequently Asked Questions

### Q: Can I delete an admin account?

**A:** You can demote an admin to student role, which removes their admin privileges. You cannot fully delete admin accounts without removing them from the system.

### Q: What happens if an event is scheduled in the past?

**A:** Events with past dates shouldn't be created. As an admin, you can delete events that were created incorrectly. For club leaders, guide them to use correct dates when creating events.

### Q: Can I change a club name after it's approved?

**A:** Yes! Click "Edit Club" and update the club name. Changes take effect immediately. Notify the club leader of the change.

### Q: How long should I hold unapproved requests?

**A:** Club creation requests should be reviewed within 24 hours. Don't let requests sit for more than a week without response. Events are now created immediately, so no approval process applies there.

### Q: What if two clubs request the same name?

**A:** Reject the duplicate/second request and suggest a variation. Keep only the first request approved.

### Q: Can an admin be a club leader?

**A:** Yes! Admins can also be club leaders and have full permissions for those clubs.

### Q: What if a club leader complains about a rejection?

**A:** Review the decision, consider their appeal, and either approve with modifications or provide clearer feedback. Keep communication professional.

### Q: How do I prevent admin account lockout?

**A:** Always maintain at least 2 active admins with full permissions to avoid accidental lockout.

### Q: Can I bulk-approve requests?

**A:** Club creation requests must be reviewed and approved individually to ensure quality control. Events no longer require approval as they're created directly.

### Q: What should I do about spam or inappropriate clubs?

**A:** Reject the request, or if already approved, delete the club and notify the platform owner. Document the incident.

### Q: How do I handle user appeals for role changes?

**A:** Review the user's reasoning, consider circumstances, and make a fair decision based on platform policies. Document your decision.

---

## Emergency Procedures

### If Account is Compromised

1. **Change your password immediately**
2. **Force logout from all devices** (if available)
3. **Notify other admins**
4. **Review recent actions** made under your account
5. **Contact platform support**
6. **Consider temporary admin suspension** if major changes detected

### If Spam/Abuse is Detected

1. **Document the content** (screenshots, timestamps)
2. **Remove the content** (delete club/event)
3. **Note the user/creator** involved
4. **Consider warnings or role restrictions**
5. **Report to platform owner**
6. **Follow up with user** if appropriate

### If System Issues Occur

1. **Try logging out and logging back in**
2. **Clear browser cache**
3. **Try different browser**
4. **Check internet connection**
5. **Wait a few minutes and retry**
6. **Contact technical support** with error messages

---

## Legal & Compliance

### Admin Code of Conduct

Admins should:

- ✅ Act professionally and fairly
- ✅ Keep user information confidential
- ✅ Follow platform policies
- ✅ Document important decisions
- ✅ Avoid favoritism
- ✅ Respond promptly to requests
- ✅ Maintain system security

Admins must not:

- ❌ Abuse admin powers
- ❌ Share private user data
- ❌ Discriminate unfairly
- ❌ Ignore requests indefinitely
- ❌ Create unauthorized content
- ❌ Access systems with bad intent
- ❌ Violate user privacy

### Data Privacy

- All user data is confidential
- Don't share user information
- Secure all uploaded files
- Delete data when appropriate
- Follow GDPR/privacy regulations
- Inform users of data collection

---

## Conclusion

As an admin, you have significant responsibility for platform health and user experience. Use your powers carefully, make decisions fairly, and maintain clear communication with all users.

**Remember:**

- Great platforms are built on trust
- Admins set the tone for the community
- Quality control protects all users
- Clear communication prevents conflicts
- Consistent standards create fairness

Thank you for helping maintain PESU Connect!

---
