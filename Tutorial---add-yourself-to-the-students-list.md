This is an initial task for Palianytsia IT students to learn how to use git and GitHub! 

Similar to [Pippo Pluto](https://palianytsia-it.herokuapp.com/students/pippo_pluto), you need to add yourself to the students list with a brief intro and a picture (can be any picture 😄 ) 

* [Create a GitHub account](https://github.com/signup) if you don't have one. 
* Fork [palianytsia.it](https://github.com/KseniiaPelykh/palianytsia.it) repo.
  
  ![image](https://user-images.githubusercontent.com/4716985/173204743-0954883c-df5b-4de6-9ae1-45fe52e62158.png)
  <img width="1619" alt="Screenshot 2022-06-11 at 21 01 16" src="https://user-images.githubusercontent.com/4716985/173204753-51939b6c-0aed-4481-97bd-9cbad2c96784.png">
* [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
* Clone your forked repo locally to your computer using `git clone {your-repo-url}` command in your terminal. Your repo url can be found here:
  
  <img width="1574" alt="Screenshot 2022-06-11 at 22 05 28" src="https://user-images.githubusercontent.com/4716985/173204879-ecb3baa7-12b9-4d9a-9fea-690866e59b89.png">
* Create a branch using `git checkout -b {your-branch-name}` command.
* Add your picture to the `public/assets/img/students` folder.
  
  <img width="466" alt="Screenshot 2022-06-11 at 21 15 15" src="https://user-images.githubusercontent.com/4716985/173205771-37442fba-5b0f-49ba-94d0-600e9c8c195f.png">
* Create you own page in the `/views/students` folder, name it `{your-unique-name}.mustache`, describing yourself and putting you picture, see [this page](https://github.com/KseniiaPelykh/palianytsia.it/blob/main/views/students/pippo-pluto.mustache) as an example.
  
  <img width="476" alt="Screenshot 2022-06-11 at 21 08 39" src="https://user-images.githubusercontent.com/4716985/173205787-99d25860-d363-4ecd-a4bc-884b90118466.png">
* Map a url to your page with the view you created in the `routes/students.js` folder.
  
  <img width="659" alt="image" src="https://user-images.githubusercontent.com/4716985/173205844-a48c4f5b-7c5d-4680-aa7f-9f66f90bf86b.png">
* Add yourself to the list of students in the `views/students/list.mustache` using as a `href` url you specified previously.
  
  <img width="902" alt="image" src="https://user-images.githubusercontent.com/4716985/173205862-d3a477be-43b1-4681-bd16-3735506b367d.png">
* Add your changes using `git add -A` command.
* Commit your changes using `git commit -m {commit-description}`.
* Push your branch using `git push -u origin {your-branch-name}`.
* Probably, if it is your first time, git will ask you for GitHub credentials. You will need to create a GitHub token - more details can be found [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token):
    * Go to your GitHub Settings
      
      <img width="279" alt="Screenshot 2022-06-11 at 21 37 37" src="https://user-images.githubusercontent.com/4716985/173205514-8fbf4bc0-5fbd-4c4c-8254-b7193dd3415e.png">
    * Then go to Developer settings
      
    ![image](https://user-images.githubusercontent.com/4716985/173206287-626e7a3b-06ce-4e7e-a1c4-0c653a0d0d04.png)
    * Navigate to Personal access token 
      
      <img width="1106" alt="Screenshot 2022-06-11 at 21 38 27" src="https://user-images.githubusercontent.com/4716985/173205538-6c552b4a-fde7-4906-923b-aeec14d672c5.png">
    * Select repo permissions and add a brief note for describing access token
      
    <img width="816" alt="Screenshot 2022-06-11 at 21 39 01" src="https://user-images.githubusercontent.com/4716985/173206257-bc9a23ef-7544-4cbd-a7a4-7edfe12483d0.png">
* Use your GitHub username and token to authorise push.  
* Go your repo and create a pull request from your fork. 
  
  <img width="1208" alt="Screenshot 2022-06-11 at 21 45 19" src="https://user-images.githubusercontent.com/4716985/173205573-93b07e54-cb1c-40ff-8fb4-22e0b74b7e51.png">
* Congrats! Your pull request should be there next to similar to [this pull request](https://github.com/KseniiaPelykh/palianytsia.it/pull/1).  😀 
  
  <img width="1187" alt="Screenshot 2022-06-11 at 21 45 54" src="https://user-images.githubusercontent.com/4716985/173205592-26266c18-3090-4419-aa61-d5ba5236368e.png">


When your pull request is approved and merged, you will see yourself in the [students list](https://palianytsia-it.herokuapp.com/students) 
