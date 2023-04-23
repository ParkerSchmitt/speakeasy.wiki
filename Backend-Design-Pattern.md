# Backend Design Pattern
The backend of Speakeasy follows the Model-View-Controller (MVC) design pattern, which is a widely used pattern in web development. In the Speakeasy backend, the MVC pattern is extended to include a mediator and repository layer, resulting in the following structure:

View Model -> Controller -> Mediator -> Repository

## View Model
The view model is responsible for defining the data structure used to represent the data that is inputted in the application. It is an abstraction of the data model used by the backend. The view model acts as a buffer between the controller and the front-end and ensures that the backend receives only the necessary data. It helps simplify requests and show what is needed for each API endpoint. The view model is tested using the corresponding test file `view-model.test.ts`.

An example view model might be written as:

```
export const MissingAmountError: Error = new Error('Missing amount from request')
export const MissingTopicError: Error = new Error('Missing topic from request')

export const InvalidAmountTypeError: Error = new Error('Amount must be a integer')
export const InvalidTopicTypeError: Error = new Error('Topic must be a string')

export interface ReceiveCardsRequest {
  amount: number
  topic: string
}

// Converts JSON strings to this viewmodel
// and asserts the results and throws errors if it is invalid
export class ReceiveCardsRequest {
  public static parse (json: object): ReceiveCardsRequest {
  type ObjectKey = keyof typeof json

  const topicKey = 'topic' as ObjectKey
  const amountKey = 'amount' as ObjectKey

  if (!json.hasOwnProperty('topic')) {
    throw MissingTopicError
  }
  if (typeof json[topicKey] !== 'string') {
    throw InvalidTopicTypeError
  }

  if (!json.hasOwnProperty('amount')) {
    throw MissingAmountError
  }
  // Must be an integer
  if (typeof json[amountKey] !== 'number' || !Number.isInteger(json[amountKey])) {
    throw InvalidAmountTypeError
  }

  return json as ReceiveCardsRequest
  }
}
```
Where, as can be seen, we make sure that the request has the needed information, and that the information sent is in the format that we expect. This is useful for frontend development & user experience as we can clearly see if something is wrong with the request made. 

## Controller
The controller is responsible for handling the incoming requests and processing the data before sending it to the mediator. The controller is also responsible for mapping the data between the view model and the mediator. It ensures that the data is formatted correctly and can be processed by the mediator. The controller is tested using the corresponding test file `controller.test.ts`.

An example controller might be written as:

```
import { type Request, type Response, type NextFunction } from 'express'
...

export interface AccountControllerConfig {
  Mediator: SignUpMediator
}

class AccountController {
  mediator: SignUpMediator
  /**
     * Creates the AccountController
     * @param config the AccountConfig- the mediator is injected into the controller as a dependency.
     */
  constructor (config: AccountControllerConfig) {
    this.mediator = config.Mediator
  }

  /**
     * PostReceiveSignup converts the JSON request to a viewmodel and attempts to upload it to the DB via the mediator.
     * @param req the Express request
     * @param res the Express response
     * @param next the next middleware
     * @returns a void promise
     */
  PostReceiveSignup = async (req: Request, res: Response, next: NextFunction): Promise<void> => {
    if (req.body == null) {
      res.status(400).json({ code: 400, response: 'No body found' })
      return
    }
    try {
      const requestObj = SignUpRequest.parse(req.body)
      await this.mediator.PostReceiveSignup(requestObj)
    } catch (error) {
      const message = 'Could not process request'
      if (error instanceof Error) {
        // We want to keep this the same as a succesful response to prevent users from knowing emails associated with this application
        // However, want to throw an error still for unit testing
        if (error === AccountExistsError) {
          res.status(200).json({ code: 200, response: 'Signed up' })
          return
        }

        res.status(400).json({ code: 400, error: error.message })
        return
      }

      res.status(500).json({ code: 500, error: message })
      return
    }

    res.status(200).json({ code: 200, response: 'Signed up' })
  }
...
```

Where each endpoint is named after the kind of request it is (GET/POST/UPDATE), followed by the name of what it does. It then attempts to parse the request using the given view model, and send it to the mediator. If there are any errors, an error is returned to the requestor.



## Mediator
The mediator is responsible for handling the interactions between the controller and the repository. It receives data from the controller, performs business logic operations, and retrieves data from the repository. The mediator also sends the data back to the controller, where it is mapped to the view model and returned to the front-end. The mediator is tested using the corresponding test file `mediator.test.ts`.

An example mediator might be written as:

```
import { type Session, type SessionData } from 'express-session'
...

export interface TopicMediatorConfig {
  Repository: TopicRepository
  MaxCards: number
}

class TopicMediator {
  repository: TopicRepository
  maxCards: number

  /**
    * Creates the AccountMediator
    * @param config the AccountMediatorConfig- the repository is injected into the mediator as a dependency.
    */
  constructor (config: TopicMediatorConfig) {
    this.repository = config.Repository
    this.maxCards = config.MaxCards
  }

  /**
    * GetReceiveTopics receives the topics from the database
    * @returns a Promise with the information in JSON
    */
  async GetReceiveTopics (): Promise<Array<{ id: number, name: string, description: string, imageUrl: string }>> {
    try {
      const response = await this.repository.receiveTopics()
      if (response === null) {
        return []
      } else {
        return response
      }
    } catch (error) {
      const message = 'Unknown Error'
      if (error instanceof Error) {
        throw error
      } else {
        throw new Error(message)
      }
    }
  }
...
```

Where each mediator method is named similarly to the controller, handles all the logic of the request and uses the repository as needed, and returns an error or the information needed for the controller.



## Repository
The repository is responsible for managing the data storage and retrieval. It is the interface between the application and the database. The repository is also responsible for performing operations such as creating, updating, and deleting records from the database. The repository is tested using the corresponding test file `repository.test.ts`.

