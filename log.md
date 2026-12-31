     # Learning log
     - Wed 7 Oct: central dogma notes
     - Thu 8 Oct: FASTA/FASTQ, downloaded HBB with curl
     - Sat 5 Dec: Unix shell Lesson 2 done (navigation, paths, ls options).     
     - Thu 10 Dec: Started Unix shell Lesson 3. Learned mkdir and mkdir -p
       (creating nested folders) and relative paths like ../project.
     - Fri 11 Dec: Lesson 3 continued: nano (Ctrl+O, Enter, Ctrl+X), where
       nano saves files, cat, touch and renaming with mv.
     - Sat 12 Dec: Finished Lesson 3 (mv, cp, cp -r, rm, wildcards * and ?).
       Notes written. Recall test next. Next: Lesson 4 (pipes and filters).
     - Tue 15 Dec: Made a catch-up plan. Next: Lesson 5 (Loops).
     - Sat 19 Dec: Finished Unix shell Lessons 5 and 6 (pipes, loops, scripts). Next: Lesson 7 and combining commands.
     - ## 2026-12-31 — Completed Unix Shell Lesson 7 (Finding Things)

     **What I learned:**
     - Text searching with `grep`: `-i` (case-insensitive), `-w` (whole-word), `-E` (extended regex), and anchors like `^` with `.` (e.g., `^.o`).
     - File searching with `find`: quoting wildcards (`"*.txt"`) so Bash doesn't expand them before `find` runs.
     - Command substitution `$(...)`: capturing a command's output and passing it as arguments (vs. `|` streaming output as input).
     - Binary file limits: recognizing when to extract metadata/text first or switch to a language like Python instead of forcing `grep` on non-text files.
     - Scripting review: positional arguments (`$1`, `$2`, `$3`) and avoiding single quotes around wildcards when expansion is intended.

     **Milestone:**
     - Finished Software Carpentry Unix Shell Lessons 1–7.

     **Next up:**
     - Combine commands into reusable pipelines and start Project 1 (Gene Dossier).
