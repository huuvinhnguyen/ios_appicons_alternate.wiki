Same issues:

https://www.reddit.com/r/iOSProgramming/comments/i5dc2j/set_alternate_icon_name_app_store_rejection/
# swift code
`
UIApplication.shared.setAlternateIconName(nil) { [weak self] error in
                            
                            if let error = error {
                                self?.handleError(error: error)
                                print("#ErrorIcon: \(error.localizedDescription)")
                            } else {
                                
                                dismiss(animated: true, completion: nil)
                                close()

                            }
                        }
`
# Demo: 
https://github.com/AnmolMalpani/AlternativeIconDemo
https://github.com/ivanhjel/ChangeAppIconProgramatically
# Tutorial: 
https://www.hackingwithswift.com/example-code/uikit/how-to-change-your-app-icon-dynamically-with-setalternateiconname