---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: template-one-page
title: site.title
permalink: /

# --- HOME ---------------------

sec1:
  person_name: Jader Duque Figueredo
  short_description: >-
      Professor in progress | Master in Computer | Artificial Intelligence | Machine Learning | Data Engineer and Analyst | Programming
  roles: '["Professor in Progress", "Researcher", "Phd Candidate"]'

  social_medias:
    - name: Linkedin
      url: http://linkedin.com/in/jaderfigueredo
      icon: "fa-linkedin"
      target: _blank
      color_icon: "#006ecf"
      color_bg: "#fff"

    - name: Github
      url: https://github.com/jaderfigueredo/
      icon: "fa-github"
      target: _blank
      color_icon: "#333"
      color_bg: "#fff"
      
  title: Introduction
  permalink: "intro"
  buttons:
    - text: Resume
      icon: "fa fa-plus"
      url:  https://busca-cv-lattes.cnpq.br/curriculo/5323391336547899
      target: _blank

    - text: "Contact Me"
      icon: "fa fa-mail"
      url: "#contact"


# --- Section 2 --------------------

sec2:
  title: About
  permalink: "about"
  content: |  
    I am a Computer Science Grad Student at Arizona State University. I enjoy problem-solving and coding. Always strive to bring 100\% to the work I do. I have worked on technologies like Python, Django, Flask, MySQL, PostgreSQL, MongoDB, HTML5, CSS, Java, C++ during my bachelor's. I have 19 months of professional work experience which helped me strengthen my experience in Python, Flask, and Django. I am passionate about developing complex applications that solve real-world problems impacting millions of users.

    - **Languages:** Python, Java, JavaScript, C, C++, HTML/CSS, Bash
    - **Databases:** MySQL, PostgreSQL, MongoDB
    - **Libraries:** NumPy, Pandas, OpenCV
    - **Frameworks:** Flask, Django, Node.js, Keras, TensorFlow, PyTorch, Bootstrap, Apache Beam
    - **Tools & Technologies:** Git, Docker, AWS, GCP, Heroku, JIRA

    Looking for an opportunity to work in a challenging position combining my skills in Software Engineering, which provides professional development, interesting experiences and personal growth.



# --- Section 3 --------------------
sec3:
  title: Experience
  permalink: "experience"
  content_columns: 1
  items:
  -   title: Zhiffy
      logo: /assets/img/exp-zhiffy-logo-1.webp
      url: https://www.zhiffy.com/
      label: Software Engineer
      content: |
          - Developed and managed the backend of an e-commerce platform using Flask, MongoDB, and AWS.
          - Worked on three web applications targeting customers, selling vendors, and admin users; built 50+ RESTful APIs with functionalities such as login/sign up, view a product, add a product to cart, checkout the order, etc.
          - Improved the response time by 20% by refactoring the codebase and changing database design and queries.
          - Added a bulk upload feature which reduced the manual work of adding products into a database.
          - **Tools:** Python, Flask, MongoDB
      period: July 2020 - Nov 2020
      location: Hyerabad, India

  -   title: Meditab
      logo: /assets/img/exp-meditab-logo-500x500.jpg
      url: https://www.meditab.com/
      label: Programmer Analyst
      content: |
          - Customized a tree-based optimization algorithm that separates drugs into distinct groups to maximize the concurrent execution of drug dispenser robots; improved an optimization algorithm that reduced the cycle-time of the automation process by 25%.
          - Devised a customized recursion algorithm to extend the functionality of the current environment to a multi-robot and multi-system environment
          - Built a modular video analytics app using Flask, OpenCV that tracks the location of each human in a multi-camera environment; utilized perspective transformation, object detection, and object tracking to find the location of a human.
          - Increased the speed of the video analytics app by 20% by using a customized YOLOv3 algorithm to perform object detection and DeepSORT algorithm for multi-object tracking.
          - **Tools:** Python, Flask, OpenCV, Keras, Tensorflow, PyTorch
      period: Dec 2018 - July 2019
      location: Ahmedabad, India

  -   title: CIGNEX Datamatics
      logo: /assets/img/exp-cignex-logo.png
      url: https://www.cignex.com/
      label: Project Trainee
      content: |
          - Designed a library management system for a local library, where we undertook activities like requirement elicitation, preparing Data Flow and Entity-Relationship diagrams.
          - Delivered a solution for a POC involving Automatic Financial Document Classifier using Natural Language Processing and Support Vector Machines with 96% accuracy on the title’s data.
          - **Tools:** Python, Scikit-learn, NLTK
      period: June 2017 - July 2017
      location: Ahmedabad, India


# --- Section 4 ---------------------------------------

sec4:
  title: Projects
  permalink: "projects"
  content_columns: 3
  items:
  -   title: Arizona State University
      image_url: /assets/img/project-music-player.png
      short_description: A music streaming web app based on Django
      content: |
          -   **Tools:** Django, HTML, CSS, Bootstrap, SQLite, AWS S3, Heroku
          -   Register/login to the web app(with OAuth-based Google Sign-In).
          -   Search and filter songs based on language and singer.
          -   Create multiple playlists and add/remove songs to/from playlist.
          -   Scroll through recently played/viewed songs.
      preview_url: https://galvanic-music.herokuapp.com/
      sources_url: https://github.com/varadbhogayata/music-player

  -   title: Arizona State University
      image_url: /assets/img/project-music-player.png
      short_description: A music streaming web app based on Django
      content: |
          -   **Tools:** Django, https://busca-cv-lattes.cnpq.br/curriculo/5323391336547899HTML, CSS, Bootstrap, SQLite, AWS S3, Heroku
          -   Register/login to the web app(with OAuth-based Google Sign-In).
          -   Search and filter songs based on language and singer.
          -   Create multiple playlists and add/remove songs to/from playlist.
          -   Scroll through recently played/viewed songs.
      preview_url: https://galvanic-music.herokuapp.com/
      sources_url: https://github.com/varadbhogayata/music-player

  -   title: Arizona State University
      image_url: /assets/img/project-music-player.png
      short_description: A music streaming web app based on Django
      content: |
          -   **Tools:** Django, HTML, CSS, Bootstrap, SQLite, AWS S3, Heroku
          -   Register/login to the web app(with OAuth-based Google Sign-In).
          -   Search and filter songs based on language and singer.
          -   Create multiple playlists and add/remove songs to/from playlist.
          -   Scroll through recently played/viewed songs.
      preview_url: https://galvanic-music.herokuapp.com/
      sources_url: https://github.com/varadbhogayata/music-player

  -   title: Arizona State University
      image_url: /assets/img/project-music-player.png
      short_description: A music streaming web app based on Django
      content: |
          -   **Tools:** Django, HTML, CSS, Bootstrap, SQLite, AWS S3, Heroku
          -   Register/login to the web app(with OAuth-based Google Sign-In).
          -   Search and filter songs based on language and singer.
          -   Create multiple playlists and add/remove songs to/from playlist.
          -   Scroll through recently played/viewed songs.
      preview_url: https://galvanic-music.herokuapp.com/
      sources_url: https://github.com/varadbhogayata/music-player



# --- Section 5 -------------------------------------

sec5:
  title: Skills
  permalink: "skills"
  items:
    - title: "Languages and Databases"
      icons:
        - url: /assets/img/python-logo-1-300x300.jpg
          name: Python
        - url: /assets/img/html5-300x300.jpg
          name: HTML5
        - url: /assets/img/css3-300x300.jpg
          name: CSS3
        - url: /assets/img/mysql-logo-1-300x300.jpg
          name: MySQL
        - url: /assets/img/postgresql-logo.png
          name: PostgreSQL
        - url: /assets/img/shell-logo-1-300x300.jpg
          name: Shell Scripting

    - title: "Libraries"
      icons:
        - url: /assets/img/numpy-logo-1-500x500.jpg
          name: NumPy
        - url: /assets/img/pandas-logo-2-500x500.jpg
          name: Pandas
        - url: /assets/img/opencv-logo-1-500x500.jpg
          name: OpenCV
        - url: /assets/img/sk-learn-logo-1-500x500.jpg
          name: scikit-learn
        - url: /assets/img/matplotlib-logo-1-500x500.jpg
          name: matplotlib

    - title: "Frameworks"
      icons:
        - url: http://127.0.0.1:4000/assets/img/django-logo.webp
          name: Django
        - url: http://127.0.0.1:4000/assets/img/flask-logo.png
          name: Flask
        - url: http://127.0.0.1:4000/assets/img/bootstrap.png
          name: Bootstrap
        - url: http://127.0.0.1:4000/assets/img/keras-logo.png
          name: Keras
        - url: http://127.0.0.1:4000/assets/img/tensorflow-logo-1.png
          name: TensorFlow
        - url: http://127.0.0.1:4000/assets/img/pytorch-logo.png
          name: PyTorch

    - title: "Other"
      icons:
        - url: http://127.0.0.1:4000/assets/img/git.png
          name: Git
        - url: http://127.0.0.1:4000/assets/img/aws.png
          name: AWS
        - url: http://127.0.0.1:4000/assets/img/heroku.png
          name: Heroku


# --- Section 6 --------------------------------------------------------

sec6:
  title: Education
  permalink: "education"
  content_columns: 2
  items:
  -   title: Arizona State University
      logo: /assets/img/exp-zhiffy-logo-1.webp
      url: https://www.zhiffy.com/
      label: Software Engineer
      content: |
          **Degree:** Master of Science in Computer Science
          
          **CGPA:** 4.0/4.0
          \
          \
          **Relevant Courseworks:**
          -   Distributed Database Systems
          -   Cloud Computing
          -   Foundations of Algorithms

      period: July 2020 - Nov 2020
      location: Tempe, USA

  -   title: Arizona State University
      logo: /assets/img/exp-zhiffy-logo-1.webp
      url: https://www.zhiffy.com/
      label: Software Engineer
      content: |
          **Degree:** Master of Science in Computer Science
          
          **CGPA:** 4.0/4.0
          \
          \
          **Relevant Courseworks:**
          -   Distributed Database Systems
          -   Cloud Computing
          -   Foundations of Algorithms

      period: July 2020 - Nov 2020
      location: Tempe, USA

  -   title: Arizona State University
      logo: /assets/img/exp-zhiffy-logo-1.webp
      url: https://www.zhiffy.com/
      label: Software Engineer
      content: |
          **Degree:** Master of Science in Computer Science
          
          **CGPA:** 4.0/4.0
          \
          \
          **Relevant Courseworks:**
          -   Distributed Database Systems
          -   Cloud Computing
          -   Foundations of Algorithms

      period: July 2020 - Nov 2020
      location: Tempe, USA

  -   title: Arizona State University
      logo: /assets/img/exp-zhiffy-logo-1.webp
      url: https://www.zhiffy.com/
      label: Software Engineer
      content: |
          **Degree:** Master of Science in Computer Science
          
          **CGPA:** 4.0/4.0
          \
          \
          **Relevant Courseworks:**
          -   Distributed Database Systems
          -   Cloud Computing
          -   Foundations of Algorithms

      period: July 2020 - Nov 2020
      location: Tempe, USA

# --- Section 7 ------------------------------------------------

sec7:
  title: Contact
  permalink: "contact"
  items:
      -   icon: fa-phone
          alt: Call me
          text: +14805722456
          link: callto:+14805722456

      -   icon: fa-envelope
          alt: Email me
          text: your@mail.com
          link: mailto:+14805722456

      -   icon: fa-github
          alt: Github
          text: My Github
          link: https://github.com/username

      -   icon: fa-linkedin
          alt: Linkedin
          text: My Linkedin
          link: https://linkedin.com/in/username

---