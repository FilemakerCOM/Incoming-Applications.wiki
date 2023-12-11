<footer>
  <nav id="wiki-index">
    <ul>
      <li><a href="#general">General</a></li>
      <li><a href="#tables">Tables</a></li>
      <li><a href="#fields">Fields</a></li>
      <li><a href="#layouts">Layouts</a></li>
      <li><a href="#next-steps">Next Steps</a></li>
    </ul>
  </nav>
</footer>

<span style="display: none !important;">
  <style>
    #wiki-index ul {
      list-style-type: none;
      padding: 0;
    }

    #wiki-index li {
      display: inline;
      margin-right: 10px;
    }

    #wiki-index a {
      text-decoration: none;
      color: #0366d6; /* GitHub link color */
    }

    #wiki-index a:hover,
    #wiki-index a:active {
      text-decoration: underline;
    }

    #wiki-index a.current {
      font-weight: bold;
    }
  </style>

  <script>
    document.addEventListener("DOMContentLoaded", function () {
      // Add 'current' class to the current page link
      var currentPage = window.location.pathname.split("/").pop();
      var links = document.querySelectorAll("#wiki-index a");

      links.forEach(function (link) {
        if (link.getAttribute("href") === currentPage) {
          link.classList.add("current");
        }
      });
    });
  </script>
</span>
