# Learnergy Admissions - Site Documentation

## Brand Info
- Company: Learnergy Nigeria Ltd
- Tagline: "Energizing Minds, Empowering Futures"
- Colors: Orange (#E86A1A), Dark Navy, White
- Copyright: © 2026 Learnergy Nigeria Ltd. All rights reserved.

## Contact Details
- Phone: +234 816 185 5200 (John), +234 705 216 6097
- WhatsApp: +234 816 185 5200
- Email: learnergynigltd@gmail.com
- Website: www.learnergynigltd.com

## Payment Details
- Bank: Wema Bank
- Account Name: Learnergy Nig Limited
- Account Number: 0127177960

---

## Pages

### 1. Home (/)
- Hero: "Transform Your Child's Learning Journey"
- Subtext: "Join hundreds of families who trust Learnergy"
- CTA button: "Enroll Now"
- Section: "We Support Learners at Every Stage"
- Cards:
  - Early Learners (Ages 3-7): Literacy, numeracy, confidence
  - Primary Learners (Ages 8-12): Subject mastery, academic habits
  - Secondary Learners (Ages 13-18): Exam prep, SATs, GCSEs, 11 Plus

### 2. About (/About)
- Section: "Our Values" / "What Drives Us"
- Values: Child-Centered, Excellence, Community, Innovation

### 3. Services (/Services)
- Header: "Comprehensive Learning Programs for Every Child"
- Subtext: "From core academics to creative arts"
- NOTE: Scroll down to document more service cards

### 4. Blog (/Blog)
- Header: "Learning Hub"
- Subtext: "Tips, guides, and success stories"
- Search bar: "Search articles..."
- Filter tabs: All, Education Tips, Parenting, Study Skills, News, Success Stories
- Currently empty: "No articles found"
- NOTE: Needs content added before launch

### 5. Enroll (/Enrollment)
- Header: "Enroll Your Child at Learnergy"
- Form sections:
  - Child Information: Full Name, Age, Current Class/Level
  - Select Services (checkbox): 
    - Core Subject Mastery (English, Maths & Science)
    - Language Learning (English & Foreign Languages)
    - NOTE: Scroll to see more options
- Requires login to submit

### 6. FAQ (/FAQ)
- Section: General
  - What age groups do you teach?
  - Where is Learnergy located?
  - What are your class sizes?
- Section: Services & Programs
  - What subjects do you offer?
  - Do you offer home or online tutoring?
  - NOTE: Scroll to see more questions

### 7. Payment (/Payment)
- Header: "Bank Transfer Details"
- Bank Name: Wema Bank
- Account Name: Learnergy Nig Limited
- Account Number: 0127177960 (with copy button)

### 8. Contact (/Contact)
- Header: "Contact Learnergy"
- Channels: Phone, WhatsApp, Email, Website
- Contact form: Name, Phone Number, Email Address
- WhatsApp CTA: "Start WhatsApp Chat"

### 9. Dashboard (/Dashboard) - Requires Login
- Welcome message: "Welcome back, [User Name]"
- Stats cards: Total Enrollments, Total Paid, Account Status
- My Enrollments section with Enroll Now button
- Quick Actions: Enroll a Child, Make a Payment, Payment History

### 10. Educator Dashboard - Requires Educator Login
- Quiz manager
- Student quiz taker
- Progress tracking
- QuizAttempts tracking

---

## Footer
- Logo + tagline
- WhatsApp icon link
- Quick Links: Home, Dashboard, About, Services, Blog, Enroll, Payment, FAQ, Contact
- Contact: phone numbers, email, website

---

## Backend Requirements (for Supabase rebuild)
- Tables needed:
  - users (id, name, email, role: parent/educator)
  - enrollments (id, user_id, child_name, age, class_level, services, status)
  - payments (id, user_id, amount, date, status)
  - quizzes (id, title, educator_id)
  - quiz_questions (id, quiz_id, question, options, answer)
  - quiz_attempts (id, quiz_id, student_id, score, date)
  - blog_posts (id, title, category, content, date)