            bool working = true;
            while(working){


                Console.Write("> ");

                
                string test = Console.ReadLine();
                var arguments = test.Split(' ');


                string[] commandArgs = new string[0];
                //wydobądź komendę
                Queue<string> callQueue = new Queue<string>();
                foreach (string arg in arguments)
                {
                    if (arg.Contains("-") || arg.Contains("/"))//jak ma się to zachować jeżelu będzie \?
                    {
                        //skopuj resztę do nowej tablicy
                        int index = Array.IndexOf(arguments, arg);
                        int argsLength = arguments.Length - index;
                        commandArgs = new string[argsLength];
                        Array.Copy(arguments, index, commandArgs, 0, argsLength);
                        break;
                    }else
                    {
                        callQueue.Enqueue(arg);
                    }
                }

                
                if (callQueue.Count == 1)
                {
                    Console.WriteLine($"Wykonuje {callQueue.Dequeue()}");
                    Console.WriteLine($"Parametry {commandArgs.ToString()}");
                }
                else if (callQueue.Count > 1)
                {
                    foreach (string call in callQueue)
                    {
                        Console.WriteLine($"Wyszukuje w poszczegolnych katalogach nazwy {call}");
                    }
                    //szukaj commendy w katalogach
                }




                //if (test == "Test")
                //{
                //    Console.WriteLine("Mam teta");
                //}

                if (test == "exit")
                    break;
            }