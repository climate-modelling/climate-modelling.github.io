# README

To add a person create a new file (filename does not matter but simply use their first name). The YAML front matter then contains information currently utilized by the publications page. The `pub_id` should match what the person's reference looks like (e.g. "M Sonnewald" for Maike Sonnewald using `nature.cls`).

Required Keywords:
- `lastname`: Last name
- `firstname`: First name
- `pub_id`: String to identify person in the bibliography
- `role`: Person's role in the group listed in the People page 
- `status`: *active* or *alumn*
- `programme`: which Masters/PhD programme you're in, which other institution you're affiliated with
- `image_path`: Person's image. Should be square. Can use otter image.

Optional Keywords:
- `website`: Linked to name on the People page
- `pronouns`: as you prefer them

Example:
```
---
lastname: "Elephant"
firstname: "Baby"
pub_id: "B Elephant"
role: "Student"
status: "active"
pronouns: "she/her"
programme: Intelligent Earth CDT
image_path: /assets/images/headshots/baby_elephant.png
website: "https://www.babyelephant.org"
---
```
