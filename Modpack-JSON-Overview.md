
``` 
automaton_version
```
- Defines the targeted version of Automaton.
- Notes:
	- Automaton will not run incorrectly targeted versions.
	- Versions can be found within (this)[LINK NEEDED] wiki page, and each version will contain a different JSON format. 
- Usage:
	```
    "automaton_version": "1.0.0a"
    ```
    - **string, non-nullable**

---

```
pack_name
```
- Defines the name of a mod pack.
- Notes:
	- This is the visual indicator in the (mod pack view page)[LINK NEEDED] to identify packs to the user.
- Usage:
	```
    "pack_name": "Metherul's Awesome Modpack"
    ```
    - **string, non-nullable**

---

```
pack_author
```
- Defines the author of a mod pack.
- Notes:
	- Use an easily_identifiable, short name that users will attribute the pack to.
- Usage:
	```
    "pack_author": "metherul"
    ```
    - **string, non-nullable**


---

```
pack_version
```
- Defines the mod pack's own version.
- Notes:
	- Use this to seperate different mod packs from each-other. For each update, change this version accordingly.
- Usage:
	```
    "pack_version": "1.0.0"
    ```
    - **string, non-nullable**


---

```
source_url
```
- Defines the source URL of a modpack.
- Notes:
	- Use this to link to a website of your choosing. 
- Usage:
	```
    "source_url": "https://nexusmods.com"
    ```
    - **string, nullable**


---