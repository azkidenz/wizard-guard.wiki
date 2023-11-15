Below is the synchronization function between local and remote elements. Through the implemented functionality, it turns out to be possible to manage the elements created on multiple devices, avoiding overwrites thanks to the use of a timestamp related to the last update.

remoteElements = download elements from the server \
localElements = read elements from local storage

Array to be sent to the server: \
elements_new \
elements_update \
elements_delete

loop remote elements:
* is it present offline?
    * yes:
        * the remote timestamp is greater than the local timestamp: update local element
        * the remote timestamp is lower than the local timestamp: is the content empty?
            * yes: nothing to do locally --> add to elements_delete
            * no: nothing to do locally --> add to elements_update
    * no:
        * create the local element

loop local elements:
* is it present online?
    * yes:
        * previously elaborated
    * no:
        * has a remote id: delete it from local storage
        * does not have a remote id: is the content empty?
            * yes: delete it from local storage --> add to a elements_delete
            * no: nothing to do locally --> add to elements_delete