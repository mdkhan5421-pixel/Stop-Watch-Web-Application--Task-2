# Stop-Watch-Web-Application--Task-2
Author Md Akram Khan


      </button>
                                    </div>

                                    {/* Keyboard Shortcuts */}
                                    <div className="mt-8 pt-6 border-t border-gray-200">
                                        <h3 className="text-sm font-semibold text-gray-700 mb-3 text-center">Keyboard Shortcuts</h3>
                                        <div className="flex flex-wrap justify-center gap-4 text-sm">
                                            <div className="flex items-center space-x-2">
                                                <kbd className="px-2 py-1 bg-gray-200 rounded text-gray-700 font-mono">Space</kbd>
                                                <span className="text-gray-600">Start/Stop</span>
                                            </div>
                                            <div className="flex items-center space-x-2">
                                                <kbd className="px-2 py-1 bg-gray-200 rounded text-gray-700 font-mono">R</kbd>
                                                <span className="text-gray-600">Reset</span>
                                            </div>
                                            <div className="flex items-center space-x-2">
                                                <kbd className="px-2 py-1 bg-gray-200 rounded text-gray-700 font-mono">L</kbd>
                                                <span className="text-gray-600">Lap</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            {/* Lap Times Sidebar */}
                            <div className="lg:col-span-1">
                                <div className="card rounded-3xl shadow-2xl p-6">
                                    <div className="flex items-center justify-between mb-6">
                                        <h2 className="text-xl font-bold text-gray-800 flex items-center">
                                            <span className="text-blue-600 mr-2"><FlagIcon /></span>
                                            Lap Times
                                        </h2>
                                        <button
                                            onClick={clearLaps}
                                            className="text-gray-500 hover:text-red-500 transition-colors duration-200 p-2 rounded-lg hover:bg-gray-100"
                                        >
                                            <TrashIcon />
                                        </button>
                                    </div>

                                    <div className="space-y-3 max-h-96 overflow-y-auto">
                                        {lapTimes.length === 0 ? (
                                            <div className="text-center py-8 text-gray-400">
                                                <div className="mx-auto mb-3 text-gray-300">
                                                    <FlagIcon />
                                                </div>
                                                <p className="text-sm">No lap times recorded yet</p>
                                                <p className="text-xs mt-1">Press "Lap" to record split times</p>
                                            </div>
                                        ) : (
                                            [...lapTimes].reverse().map((lap, reverseIndex) => {
                                                const originalIndex = lapTimes.length - 1 - reverseIndex;
                                                const split = originalIndex === 0 ? lap.time : lap.time - lapTimes[originalIndex - 1].time;
                                                
                                                return (
                                                    <div key={lap.index} className="lap-item flex items-center justify-between p-3 bg-gray-50 rounded-xl transition-colors duration-200">
                                                        <div className="flex items-center space-x-3">
                                                            <div className="w-8 h-8 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center text-sm font-semibold">
                                                                {lap.index}
                                                            </div>
                                                            <div>
                                                                <div className="font-mono font-semibold text-gray-800">{formatTime(lap.time)}</div>
                                                                <div className="text-xs text-gray-500">+{formatTime(split)}</div>
                                                            </div>
                                                        </div>
                                                        <div className="text-xs text-gray-400">
                                                            {lap.timestamp.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}
                                                        </div>
                                                    </div>
                                                );
                                            })
                                        )}
                                    </div>

                                    {/* Lap Statistics */}
                                    {lapStatistics && (
                                        <div className="mt-6 pt-4 border-t border-gray-200">
                                            <h3 className="text-sm font-semibold text-gray-700 mb-3">Statistics</h3>
                                            <div className="space-y-2 text-sm">
                                                <div className="flex justify-between">
                                                    <span className="text-gray-600">Best Lap:</span>
                                                    <span className="font-mono font-semibold text-green-600">{formatTime(lapStatistics.best)}</span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-600">Worst Lap:</span>
                                                    <span className="font-mono font-semibold text-red-600">{formatTime(lapStatistics.worst)}</span>
                                                </div>
                                                <div className="flex justify-between">
                                                    <span className="text-gray-600">Average:</span>
                                                    <span className="font-mono font-semibold text-gray-800">{formatTime(lapStatistics.average)}</span>
                                                </div>
                                            </div>
                                        </div>
                                    )}
                                </div>
                            </div>
                        </div>

                        {/* Features Info */}
                        <div className="card mt-12 rounded-3xl shadow-2xl p-8">
                            <h2 className="text-2xl font-bold text-gray-800 mb-6 text-center flex items-center justify-center">
                                <span className="text-yellow-500 mr-2"><StarIcon /></span>
                                Features
                            </h2>
                            <div className="grid md:grid-cols-3 gap-6">
                                <div className="text-center">
                                    <div className="w-16 h-16 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center mx-auto mb-3 feature-icon">
                                        <GaugeIcon />
                                    </div>
                                    <h3 className="font-semibold text-gray-800 mb-2">Precision Timing</h3>
                                    <p className="text-gray-600 text-sm">Millisecond accuracy using performance.now() API</p>
                                </div>
                                <div className="text-center">
                                    <div className="w-16 h-16 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-3 feature-icon">
                                        <SmartphoneIcon />
                                    </div>
                                    <h3 className="font-semibold text-gray-800 mb-2">Responsive Design</h3>
                                    <p className="text-gray-600 text-sm">Optimized for desktop, tablet, and mobile devices</p>
                                </div>
                                <div className="text-center">
                                    <div className="w-16 h-16 bg-purple-100 text-purple-600 rounded-full flex items-center justify-center mx-auto mb-3 feature-icon">
                                        <KeyboardIcon />
                                    </div>
                                    <h3 className="font-semibold text-gray-800 mb-2">Keyboard Shortcuts</h3>
                                    <p className="text-gray-600 text-sm">Quick controls with spacebar, R, and L keys</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            );
        }

        // Render the app
        ReactDOM.render(<Stopwatch />, document.getElementById('root'));
    </script>
</body>
        </html>
