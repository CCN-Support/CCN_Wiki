Resources and Learning
======================

CCN has compiled a list of useful resources for learning about data analysis, coding, and research science. They are provided below in both Table and filterable Directory formats, making it easy to identify resources by topic.


Resource List - Table
---------------------

.. raw:: html


   <p>
      Search the table, scroll horizontally through all topics, or click a
      topic heading to show only resources covering that topic.
   </p>

   <iframe
      src="_static/resources_matrix_preview_with_links.html"
      title="Complete 17-topic resource matrix"
      style="width: 100%; height: 550px; border: 1px solid #d9dee7; border-radius: 8px;"
      loading="lazy">
   </iframe>

   <p style="margin-top: 1em;">
      [<a href="_static/Resources%20Table.xlsx" download>
         Click to download this table as an Excel spreadsheet
      </a>]
   </p>


Resource List - Directory 
-------------------------

The directory below allows you to easily see which topics each resource addresses and filter by one or more topics.

On mobile devices, the directory may be easier to navigate than the table above.

.. raw:: html

   <iframe
      id="resources-directory"
      src="_static/resources_directory_with_links.html"
      title="Resources Directory"
      style="width: 100%; min-height: 200px; border: 0; overflow: hidden;"
      scrolling="no">
   </iframe>

   <script>
   (function () {
       const frame = document.getElementById('resources-directory');

       window.addEventListener('message', function (event) {
           if (event.origin !== window.location.origin) {
               return;
           }

           if (!event.data || event.data.type !== 'resources-directory-height') {
               return;
           }

           frame.style.height = event.data.height + 'px';
       });
   })();
   </script>

----

Upcoming Workshops
------------------

Hoffman Fundamentals & Working With Slurm
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This workshop will go over fundamentals of computing on UCLA's Hoffman2 cluster and provide an introduction to working with slurm job scheduler.

- Date: Wed 1/27 11-12:30 location TBD
- Instructor: Haiyan Wang
- Location: TBD

`Sign-Up <https://urldefense.com/v3/__https://forms.gle/jzXRYz8tCHtp2t7o8__;!!F9wkZZsI-LA!H7h938oe1indSbVV_dscn4ND0pgz_fJbqjzTsyhtJPTyQwAOWXbfP-cURQaS9y-KDyblXTp78TTEF159k5ULVJTvtGCP$>`_

----

ICA for Neuroimaging
~~~~~~~~~~~~~~~~~~~~

This workshop will cover the fundamentals of independent component analysis as it is applied in neuroimaging applications.

- Date: Wed 2/3 11-12pm
- Instructor: Ariana Anderson
- Location: Zoom

`Sign-Up <https://urldefense.com/v3/__https://forms.gle/Cqcf39TMWmcgDym1A__;!!F9wkZZsI-LA!H7h938oe1indSbVV_dscn4ND0pgz_fJbqjzTsyhtJPTyQwAOWXbfP-cURQaS9y-KDyblXTp78TTEF159k5ULVAqoROFp$>`_

----

MR-Data Visualization
~~~~~~~~~~~~~~~~~~~~~

- Date: Wed 2/24 11-12 - location TBD
- Instructor: Lucina Uddin
- Location: TBD

`Sign-Up <https://urldefense.com/v3/__https://forms.gle/w8QMfGtqyW37AULv9__;!!F9wkZZsI-LA!H7h938oe1indSbVV_dscn4ND0pgz_fJbqjzTsyhtJPTyQwAOWXbfP-cURQaS9y-KDyblXTp78TTEF159k5ULVHFgkPYs$>`_

----

Electrophysiology of Brain Dynamics Affinity Group Workshops
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

These are in-person events only! `Sign up here! <https://urldefense.com/v3/__https://forms.gle/8Fg2bMCWDRsBNRTs5__;!!F9wkZZsI-LA!HlQOVkY9S4m5lq5svCembrtpsPahZlGUqbnPDSshv5LrbVgnJPh-Mk-PSpHWOncDgLDkZF4O8jlcqccNo8Z7vi96Y7qL$>`_

View the website `here! <https://urldefense.com/v3/__https://sites.google.com/g.ucla.edu/ebdworkshop/home__;!!F9wkZZsI-LA!HlQOVkY9S4m5lq5svCembrtpsPahZlGUqbnPDSshv5LrbVgnJPh-Mk-PSpHWOncDgLDkZF4O8jlcqccNo8Z7vo8RhGck$>`_
 
**Workshop 1: Python/MNE Workshop on EEG data preprocessing.**
  This session will cover data wrangling and denoising using MNE, a Python library.

- Session 1: Friday, December 11th, 10a-1p, Zoom
- Session 2: Friday, January 15, 10a-1p, room GH-122
- Session 3: Friday, January 22, 10a-1p, room GH-122
 
 
**Workshop2: Matlab/EEGLAB Workshop on EEG data preprocessing.** 
  This workshop will cover data wrangling and denoising using EEGLAB, a matlab library. We will cover EEGLAB  Prep, which is the Python implementation as well.
  
- Session 1: Friday April 9th, 2027, 10a-1pm - Zoom
- Session 2: Friday April 16, 2027, 10a-1pm - Room GH-113
- Session 3: Friday April 23, 2027, 10a-1pm - Room GH-113

----

Past Workshops
------------------

HPC (Hoffman2) Fundamentals
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Wed Dec 2 11-11:50am - location Semel 17-256, in-person

**By Haiyan Wang**

Thank you all for attending!

Topics included:

- Connecting to Hoffman2
- Setup personal environment on Hoffman2
- How to request interactive mode, batch mode and use job array
- How to use modules
- Mamba and Container

----

Neuroimaging Workflows - General Principles & Best Practices
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Wed Oct 21 11-11:50am -  Semel 27-418/28-221, in-person

**By Robert Welsh**

Thank you all for attending! `View workshop notes here! <https://drive.google.com/file/d/1Ezw9L0QbfCTe0tmDgZwX-jkX0bHF0PBI/view>`_

Topics included:

- Concepts of scientific stewardship, why it matters
- Study design & protocol planning
- Data acquisition best practices
- Quality control
- Data organization & management
- Reprocessing & analysis pipelines
- Compliance & data sharing
- CCN resources & support

This is an interactive workshop!

