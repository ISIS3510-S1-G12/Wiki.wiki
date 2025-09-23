
# 1. Value proposition complement

## 1.1. Smart Features and Value Generation

The smart features of **SUMAQ**, such as real-time crowd estimates, personalized recommendations, and pre-ordering, help generate value by saving users time, reducing stress, and improving decision-making. 

Students can quickly find restaurants that fit their schedule, budget, and dietary preferences, which increases convenience and user satisfaction.

---

## 1.2. CAS (Complex Adaptive System) Features and Value Generation

The CAS features, such as dynamic restaurant recommendations based on user behavior, adaptive promotions, and predictive suggestions, help generate value by learning from the collective behavior of students. 

This allows the app to optimize restaurant visibility, reduce food waste, and continuously improve the user experience as patterns evolve, creating a system that benefits both students and restaurant owners.

# 2. UI/UX Desing 

## Colour Palette

Having two distinct color palettes for the User and Restaurant sides of the app provides a clear visual separation of roles while keeping a shared foundation of neutral and warm tones (#E5E5E6, #C37F53, #72322B). This duality enhances usability by helping each group: students/staff and restaurant owners immediately recognize their environment and feel that the app is tailored to their specific needs. It reinforces SUMAQ’s mission of connecting both sides of the gastronomic experience while acknowledging that their perspectives and priorities are different.


### User side palette

The use of purple (#792765) and rose (#A06596) for the User side communicates variety, creativity, and personalization, reflecting how SUMAQ helps students and staff break monotony and explore new food options. These tones suggest a sense of community and inclusiveness, encouraging users to discover promotions, track their budget, and enjoy a richer eating experience. In this way, the palette aligns with the app’s value proposition of making food choices more efficient, enjoyable, and diverse for the Uniandes community.

<img width="70%" alt="Captura de pantalla 2025-09-12 a la(s) 10 18 45 p m" src="https://github.com/user-attachments/assets/3757d485-d0a4-4560-9a7d-c59df20d957f" />

### Restaurant side palette

For restaurants, teal (#276F79) and light blue (#6BB8B2) convey trust, clarity, and professionalism. These colors highlight the app as a reliable channel for communicating menus, promotions, and real-time availability. The cooler palette strengthens the perception of SUMAQ as a transparent and data-driven partner, helping restaurants optimize visibility and attract more customers. It emphasizes efficiency and reliability/values essential for businesses looking to grow and differentiate themselves in a competitive environment.

<img width="70%" alt="Captura de pantalla 2025-09-12 a la(s) 10 19 11 p m" src="https://github.com/user-attachments/assets/9fe88dbc-f000-47d7-bb2d-00a0d5266b9e" />

## Fonts


### Mukta

<img width="176" height="72" alt="Captura de pantalla 2025-09-12 193531" src="https://github.com/user-attachments/assets/739ef44e-9119-4546-afc8-fbb680c85ab3" />

**Justification**

* Mukta’s open and humanist forms make it ideal for titles that must immediately capture attention.
* It projects clarity and transparency, aligning with SUMAQ’s promise of reducing uncertainty around menus, waiting times, and offers.
* Its slightly warmer tone creates a welcoming first impression, which resonates with the app’s role as a daily guide for students and staff.

**Usage**

* **Main titles:** Use Mukta Bold/Extrabold to highlight core sections.
* Acts as the visual anchor of each screen, making navigation intuitive.
* **Consistency rule:** Restrict usage mainly to headings, keeping Mukta distinctive and impactful.

**Benefits**

* Ensures users quickly identify where they are within the app.
* Gives SUMAQ a memorable and modern look while staying accessible.
* Performs well across different screen sizes without losing legibility.

### Montserrat

**Justification**

* Montserrat’s geometric precision and rhythm make it a perfect complement to Mukta.
* It provides stability and readability for supporting text, such as subtitles, menus, and real-time restaurant details.
* Its widespread use in UI design reinforces familiarity and trust, reducing friction for first-time users.

**Usage**

* **Subtitles:** Use Montserrat to create a clear distinction from body text.
* **Body text:** Use Montserrat Regular for reviews, promotions, chatbot suggestions, etc.
* **Role in hierarchy:** Serves as the foundation for continuous reading and data-heavy screens (e.g., offers list, restaurant details).

**Benefits**

* Optimized for long-form text and repetitive daily interactions.
* Works seamlessly across captions, buttons, and labels without losing harmony.
* Enhances SUMAQ’s credibility as a reliable source of real-time information.

## Icons and Images

- **Icons:**  
  The Sumaq team used universal icons so that users can quickly understand their meaning without additional explanation. Icons are line-based, minimalist, and consistent in style to maintain visual harmony in the app. We did not use icons in the navigation bar, only text labels. This avoids confusion and ensures that users immediately understand the main sections.  

  - **Magnifying glass for search**  
    <img width="213" height="74" alt="image" src="https://github.com/user-attachments/assets/1b8f394c-1217-43fe-96dc-bf3ddcb34d3f" />  

  - **Chat bubble for chatbot**  
    <img width="241" height="57" alt="image" src="https://github.com/user-attachments/assets/c080f4dd-e2ff-4f10-880a-6143eff5b53f" />  

  - **Stars for rating**  
    <img width="160" height="126" alt="image" src="https://github.com/user-attachments/assets/20efa6d7-424b-4604-a450-b03693058c5c" />  

  - **Back arrow for returning**  
    <img width="91" height="83" alt="image" src="https://github.com/user-attachments/assets/8f92bbab-fb10-480f-85da-d9dab5cf4c3e" />  

- **Images:**  
  - High quality food photography with natural lighting, so the user can get to know the food offer in the app.  
  - Restaurant logos: circular or rounded shapes for familiarity and recognition.  
  - Consistency in aspect ratio for dish photos to maintain alignment. 

## UI Prototype

| | | |
|---|---|---|
| <img width="280" src="https://github.com/user-attachments/assets/19421e7f-d37d-415c-af07-3291417ec3f7" /> | <img width="280" src="https://github.com/user-attachments/assets/9ca07947-9cb5-435e-a13f-3ecec1330f18" /> | <img width="280" src="https://github.com/user-attachments/assets/be3d0452-4490-4921-abc5-1b35435abf20" /> |

**Figma link:** [View Prototype](https://www.figma.com/design/SnkpZFFoFKHR3ITLLfDl2i/moviles?node-id=2077-8133&t=zMGBuiDNzqkguR8A-1)

## Navigational Patterns
### Navigation Patterns of the User Side

#### 1. Tabbed navigation
- Navbar with four tabs:  
  - Home 
  - Favorites 
  - Offers 
  - Review History  
- Allows quick switching between main sections.

#### 2. Search-based navigation
- Search bar below the tabs.  
- Includes:  
  - Text field ("Search your restaurant")  
  - Search button (magnifying glass icon)  
  - Chatbot 
- Enables direct access to restaurants.

#### 3. Map navigation
- Map with restaurant pins.  
- Provides a visual way to locate restaurants in the area near to them.

#### 4. List/card navigation
- Scrollable list of restaurants under the map.  
- Each card shows:  
  - Star rating  
  - Name and category  
  - Offer information  
  - Restaurant logo or image  

#### 5. Profile shortcut navigation
- Image of the user in the top right corner, leading to user profile.

### Navigation Patterns of the Restaurant Side

#### 1. Tabbed navigation
- Tabs for switching between restaurant specific sections:  
  - Menu 
  - Offers  
  - Review  
- Provides clear access to different types of restaurant content.

#### 2. Back navigation
- Back arrow next to the restaurant name.  
- Allows returning to the previous screen.

#### 3. Spatial navigation
- Embedded map showing the restaurant’s location.  
- Helps users connect the menu with the physical place.

#### 4. Contextual action
- Busiest Hours button with an analytics icon.  
- Offers time based insights about the restaurant’s activity.

#### 5. Search-based navigation
- Search bar labeled Search a dish with filters.  
- Lets users quickly filter the menu.

#### 6. List/card navigation
- Scrollable menu items shown as cards.  
- Each card includes:  
  - Star rating  
  - Dish name  
  - Short description  
  - Food image


# 3. Native Prototype

**Flutter repo:** [github.com/ISIS3510-S1-G12/flutter](https://github.com/ISIS3510-S1-G12/flutter.git)  
**Swift repo:** [github.com/ISIS3510-S1-G12/Swift-Sumaq](https://github.com/ISIS3510-S1-G12/Swift-Sumaq.git)

---

## Swift Prototype

| #  | Page                             | Views |
|----|----------------------------------|-------|
| 1  | Loading page                     | <img width="280" src="https://github.com/user-attachments/assets/bc59f90a-d510-42d9-b70f-07863030c32a" /> |
| 2  | Choose user                      | <img width="280" src="https://github.com/user-attachments/assets/129c922d-8c08-414e-8696-1e0f91f92f49" /> |
| 3  | Login/Register - User side       | <img width="280" src="https://github.com/user-attachments/assets/dc250842-5cd2-4544-8c6f-dde465cba1ce" /> |
| 4  | Login/Register - Restaurant side | <img width="280" src="https://github.com/user-attachments/assets/7ec5f2bb-5767-49fd-b918-dab7215112ab" /> |
| 5  | Login - User side                | <img width="280" src="https://github.com/user-attachments/assets/1eb962fe-a22e-4e1f-aec4-67a3a2a05cb3" /> |
| 6  | Register - Restaurant side       | <img width="280" src="https://github.com/user-attachments/assets/e1c2a21d-5ac7-4bee-80d7-af5e77520b31" /> |
| 7  | Register - User side             | <img width="280" src="https://github.com/user-attachments/assets/5b507d10-945f-44ad-8777-ff00b90c9b6f" /> |
| 8  | Register - Restaurant side       | <img width="280" src="https://github.com/user-attachments/assets/f16b16cf-08ad-4421-a0e2-770a222f3c62" /> |
| 9  | Home page - User side            | <img width="280" src="https://github.com/user-attachments/assets/0364363f-ce4a-46ba-9efb-f5ecf189e08c" /> <img width="250" src="https://github.com/user-attachments/assets/1c6adf7a-ad25-43f8-a1ce-39c4bfeb7aa2" /> |
| 10 | Favorites - User side            | <img width="280" src="https://github.com/user-attachments/assets/ff5ded92-d38c-4d85-9c37-6d352ca859a3" /> <img width="250" src="https://github.com/user-attachments/assets/b56e0724-a682-430e-8969-62f6774e8c83" /> |
| 11 | Offers - User side               | <img width="280" src="https://github.com/user-attachments/assets/a31fd4b8-14cc-4e62-98c9-cc0620f5a1a5" /> <img width="280" src="https://github.com/user-attachments/assets/aaebf83f-a996-4b51-b611-c94ea7acde5a" /> |
| 12 | Review history - User side       | <img width="280" src="https://github.com/user-attachments/assets/8ed766a6-2888-4f4c-9bf3-4a328b4301bf" /> <img width="280" src="https://github.com/user-attachments/assets/1eb8353b-84c0-4f8b-8628-13fcd46a6e5d" /> |
| 13 | Home - Restaurant side           | <img width="250" src="https://github.com/user-attachments/assets/edac9499-c5d2-4a81-ae2a-b25b493301a0" /> <img width="260" src="https://github.com/user-attachments/assets/e562ecf4-826f-4114-8599-44ba4276e5b9" /> |
| 14 | Upload your menu                 | <img width="400" src="https://github.com/user-attachments/assets/2997606c-8ddf-474a-b5f4-936f998db65b" /> <img width="400" src="https://github.com/user-attachments/assets/d463e0d3-981e-45ec-810c-8dafb070c143" /> |
| 15 | Restaurant detail - User side    | <img width="280" src="https://github.com/user-attachments/assets/9efeebd7-2de8-45ab-8905-4a76f53da2f5" /> |

---

## Flutter Prototype

| #  | Page                             | Views |
|----|----------------------------------|-------|
| 1  | Choose user                      | <img width="280" src="https://github.com/user-attachments/assets/bdea8131-5459-4e2a-a29e-34d289be7aaf" /> |
| 2  | Login/Register - User side       | <img width="280" src="https://github.com/user-attachments/assets/23fdda33-cdef-4644-9b61-ac0d080e29c5" /> |
| 3  | Login/Register - Restaurant side | <img width="280" src="https://github.com/user-attachments/assets/104f97f2-d1f8-422e-9326-7e3af865d383" /> |
| 4  | Login - User side                | <img width="280" src="https://github.com/user-attachments/assets/d65e4019-0dbe-4e73-a14d-927e501969db" /> |
| 5  | Login - Restaurant side          | <img width="280" src="https://github.com/user-attachments/assets/655104e3-a336-4e3e-90bd-09132f56ecd6" /> |
| 6  | Register - User side             | <img width="280" src="https://github.com/user-attachments/assets/961d1a57-9826-4b56-810d-88bd45d75e92" /> |
| 7  | Register - Restaurant side       | <img width="280" src="https://github.com/user-attachments/assets/58a00ad3-e7e2-47ab-ab02-8dcd0386025d" /> |
| 8  | Home page - User side            | <img width="280" src="https://github.com/user-attachments/assets/8d9e4c1a-6bcf-4fc0-8c4a-232fb3f1b3b0" /> <img width="280" src="https://github.com/user-attachments/assets/927cfa5c-d05d-4c9e-9fbb-892aee80172d" /> |
| 9  | Favorites - User side            | <img width="280" src="https://github.com/user-attachments/assets/5c23231f-77a5-4cf2-9dcb-660a8964b043" /> <img width="280" src="https://github.com/user-attachments/assets/b967e8b4-5f95-4dc9-882e-b87a05df5c74" /> |
| 10 | Offers - User side               | <img width="280" src="https://github.com/user-attachments/assets/4aafe4a8-abe1-4dff-ba5b-b2e400ae504d" /> |
| 11 | Review history - User side       | <img width="280" src="https://github.com/user-attachments/assets/64ad578a-f72e-4897-8ba8-e03b9855d724" /> |
| 12 | Home - Restaurant side           | <img width="280" src="https://github.com/user-attachments/assets/269f541a-c6b9-4971-b92c-208671181424" /> |
| 13 | Upload your menu                 | <img width="320" src="https://github.com/user-attachments/assets/555b689e-bee9-479f-9374-0e7628adfeaf" /> <img width="320" src="https://github.com/user-attachments/assets/86f9281c-d64d-4c45-a612-183dfe4e39ad" /> |
| 14 | Offers restaurants               | <img width="280" src="https://github.com/user-attachments/assets/4767f54d-b061-4883-ba4c-6426797b7423" /> |
| 15 | Restaurant detail - User side    | <img width="280" src="https://github.com/user-attachments/assets/28d3f8cf-55fa-40cc-8b63-48b35129e519" /> |
