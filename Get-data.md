      let todoEndpoint: String = "https://www.bitm.org.bd/"
            Alamofire.request(todoEndpoint, method: .get)
                .responseJSON { response in
                    // ...
                 print(todoEndpoint)
                    
        }
          