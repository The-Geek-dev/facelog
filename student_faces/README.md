# student_faces/

This folder holds the reference face images that FACELOG compares against when it marks attendance. It is intentionally empty in the repository: face images are personal data and are git-ignored.

## How images get here

The normal way is through the app. When a student is registered with `POST /api/register` (the "Register New Student" section of the frontend), the backend:

1. checks that the photo contains exactly one face,
2. saves it here as `<student_id>.jpg`, and
3. stores that path (`student_faces/<student_id>.jpg`) in the `image_path` column of the `students` table in `attendance.db`.

## File naming

- One image per student, named exactly after the student's ID as it was entered at registration, with a `.jpg` extension. Example: a student registered with ID `STU001` is stored as `student_faces/STU001.jpg`.
- The image should be a clear, front-facing photo with a single face.

Recognition reads the path from the database, not from the folder. Dropping a file in here by hand only works if the `students` table already has a row whose `image_path` points to it. Students added through `POST /api/register/bulk` are saved with an empty `image_path`, so they cannot be recognised until a photo is linked to them.

## Privacy

Only enroll people who have given their consent, and never commit the contents of this folder. See the Privacy section of the main README.
