API docs for reading data - https://firebase.google.com/docs/firestore/query-data/get-data#web_4
(Firebase Config can be obtained from the firebase console)

SDK docs - https://firebase.google.com/docs/reference/js/firestore_

DB :-  ic-pump-fun
Collection :- tokens-list

## Schema for a token

key : token_root

```
created_at: 20 September 2024 at 22:54:10.707 UTC+5:30
(timestamp)
description: "Clown around and find out "
(string)
is_nsfw: false
(boolean)
link: "/token/info/26coa-giaaa-aaaal-qmvoq-cai/iii5b-x73mi-vxin7-ulemh-kzjtu-hfkjn-fi4gj-kh5qk-usffr-3s7y6-uae"
(string)
logo: "<base64_image string>"
(string)
name: "Clown Bankman-Fried"
(string)
token_name: "Clown Bankman-Fried"
(string)
token_symbol: "CBF"
(string)
user_id: "iii5b-x73mi-vxin7-ulemh-kzjtu-hfkjn-fi4gj-kh5qk-usffr-3s7y6-uae"
(string)
```

### APIs
- list in reverse timestamp order (Do check the schema above or in firestore and adapt)

<img width="1014" alt="Screenshot 2025-03-20 at 12 21 11 PM" src="https://github.com/user-attachments/assets/737f4df8-4e19-429d-8647-0b8ce6f04b6f" />


- get individual token details
<img width="1044" alt="Screenshot 2025-03-20 at 12 38 49 PM" src="https://github.com/user-attachments/assets/7e3cd1b9-b3b7-4879-a8e2-bfa7b63b57fc" />


