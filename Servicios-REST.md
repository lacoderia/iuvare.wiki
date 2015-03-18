El proyecto tiene los siguientes servicios

Request
* get_pending(user_id)
* change_status(id, new_state_id)


Invitation
* send_with_token(user_id, recipient_email, recipient_name)

User
* get_ciclo(user_id)

Test
* get_questions(id)
* get_test_score(id, test_id)

Question
* get_answers(id)