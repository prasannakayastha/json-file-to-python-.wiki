Welcome to the json-file-to-python- wiki!

import json

project_people ='''
   {
   "project_members" : [
      {
         "created_by_id" : null,
         "id" : 20,
         "invite_accepted_at" : null,
         "created_at" : "2018-02-02T19:17:56.486Z",
         "ldap" : false,
         "user" : {
            "id" : 2,
            "username" : "timp",
            "email" : "tim.port@looptechnologies.com"
         },
         "source_id" : 11,
         "updated_at" : "2018-02-02T19:17:56.486Z",
         "invite_token" : null,
         "access_level" : 50,
         "source_type" : "Project",
         "user_id" : 2,
         "override" : false,
         "notification_level" : 3,
         "requested_at" : null,
         "expires_at" : null,
         "invite_email" : null
      },
      {
         "requested_at" : null,
         "override" : false,
         "notification_level" : 3,
         "invite_email" : null,
         "expires_at" : null,
         "access_level" : 50,
         "source_type" : "Project",
         "user_id" : 3,
         "user" : {
            "email" : "steven.smith@looptechnologies.com",
            "id" : 3,
            "username" : "stevens"
         },
         "ldap" : false,
         "updated_at" : "2018-03-14T01:04:05.244Z",
         "source_id" : 11,
         "invite_token" : null,
         "created_by_id" : 2,
         "id" : 23,
         "invite_accepted_at" : null,
         "created_at" : "2018-03-14T01:04:05.244Z"
      },
      {
         "user" : {
            "email" : "glennm@looptechnologies.com",
            "username" : "glennm",
            "id" : 4
         },
         "ldap" : false,
         "invite_token" : null,
         "updated_at" : "2018-03-14T01:04:23.691Z",
         "source_id" : 11,
         "invite_accepted_at" : null,
         "created_by_id" : 2,
         "id" : 24,
         "created_at" : "2018-03-14T01:04:23.691Z",
         "requested_at" : null,
         "notification_level" : 3,
         "override" : false,
         "invite_email" : null,
         "expires_at" : null,
         "source_type" : "Project",
         "access_level" : 50,
         "user_id" : 4
      },
      {
         "invite_email" : null,
         "expires_at" : null,
         "requested_at" : null,
         "override" : false,
         "notification_level" : 3,
         "user_id" : 5,
         "access_level" : 50,
         "source_type" : "Project",
         "updated_at" : "2018-03-14T01:04:23.886Z",
         "source_id" : 11,
         "invite_token" : null,
         "user" : {
            "username" : "MGilmour",
            "id" : 5,
            "email" : "matthew.gilmour@looptechnologies.com"
         },
         "ldap" : false,
         "created_at" : "2018-03-14T01:04:23.886Z",
         "id" : 25,
         "created_by_id" : 2,
         "invite_accepted_at" : null
      },
      {
         "requested_at" : null,
         "notification_level" : 3,
         "override" : false,
         "invite_email" : null,
         "expires_at" : null,
         "source_type" : "Project",
         "access_level" : 30,
         "user_id" : 9,
         "user" : {
            "email" : "hong.wang@looptechnologies.com",
            "username" : "hongw",
            "id" : 9
         },
         "ldap" : false,
         "invite_token" : null,
         "source_id" : 11,
         "updated_at" : "2018-05-22T22:56:02.957Z",
         "invite_accepted_at" : null,
         "created_by_id" : 2,
         "id" : 52,
         "created_at" : "2018-05-22T22:56:02.957Z"
      },
      {
         "access_level" : 40,
         "source_type" : "Project",
         "user_id" : 8,
         "override" : false,
         "notification_level" : 3,
         "requested_at" : null,
         "expires_at" : null,
         "invite_email" : null,
         "id" : 53,
         "created_by_id" : 5,
         "invite_accepted_at" : null,
         "created_at" : "2018-05-22T23:02:17.233Z",
         "ldap" : false,
         "user" : {
            "email" : "xirui.wang@looptechnologies.com",
            "id" : 8,
            "username" : "xirui"
         },
         "updated_at" : "2018-06-06T02:27:22.800Z",
         "source_id" : 11,
         "invite_token" : null
      }
   ]
   }

   '''

data = json.loads(project_people)

for x in data['project_members']:
   print(x["user"])
